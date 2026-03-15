1) Concrete logic / math bugs (real defects)
1.1 Wrong variables in log statements (copy/paste error)
These three lines log landGap for Air and Naval:
LuaLOG(string.format("RNGLOG_FFA_AUDIT | AirGap: %.2f | RawEnemyAir: %.2f | MyAir: %.2f", landGap, (enemyThreat.AntiAir or 0), (myThreat.AntiAirNow or 0)))LOG(string.format("RNGLOG_FFA_AUDIT | NavalGap: %.2f | RawEnemyNaval: %.2f | MyNaval: %.2f", landGap, (enemyThreat.Naval or 0), (myThreat.NavalNow or 0)))Show more lines
✅ Fix:
LuaLOG(string.format("RNGLOG_FFA_AUDIT | AirGap: %.2f | RawEnemyAir: %.2f | MyAir: %.2f", airGap, (enemyThreat.AntiAir or 0), (myThreat.AntiAirNow or 0)))LOG(string.format("RNGLOG_FFA_AUDIT | NavalGap: %.2f | RawEnemyNaval: %.2f | MyNaval: %.2f", navalGap, (enemyThreat.Naval or 0), (myThreat.NavalNow or 0)))``Show more lines
This matters because if you’re tuning off logs, you’ve been tuning blind.

1.2 Inconsistent “highestPhase” source (local vs brainIntel)
You compute:
Lualocal highestPhase = math.max(brainIntel.LandPhase or 0, brainIntel.AirPhase or 0, brainIntel.NavalPhase or 0)Show more lines
…but later use brainIntel.HighestPhase in the “Strategy/Phase bonuses”:
Luaif (brainIntel.HighestPhase or 0) > 1 then   ...   economyUpgradeSpend = economyUpgradeSpend + (0.03 * (brainIntel.HighestPhase or 0))endShow more lines
If brainIntel.HighestPhase is stale/unset while LandPhase/AirPhase/NavalPhase is correct, your eco scaling becomes inconsistent and your later ecoMin uses the local highestPhase. That leads to contradictory behavior.
✅ Fix: use one source. Prefer the local, because you already computed it:
Luaif highestPhase > 1 then   ...   economyUpgradeSpend = economyUpgradeSpend + (0.03 * highestPhase)endShow more lines

1.3 Section 6 log prints a value before assignment
You log:
LuaLOG(string.format("RNGLOG_EXPANSION_AUDIT | Intent: %.2f | Cap: %.2f | Final: %.2f", landIntent, (caps and caps.Land or 0), self.ProductionRatios.Land))Show more lines
…but at that point you have not assigned:
Luaself.ProductionRatios.Land = newLandShow more lines
So "Final" is the previous loop’s value, not the current newLand.
✅ Fix:
LuaLOG(string.format("RNGLOG_EXPANSION_AUDIT | Intent: %.2f | Cap: %.2f | Final: %.2f", landIntent, (caps and caps.Land or 0), newLand))Show more lines

1.4 navalProjection is never changed (dead variable)
You declare:
Lualocal navalProjection = 1.0Show more lines
But never modify it, while landProjection changes. That means naval risk is always “full strength” even on maps where naval interaction is gated/stalled, and your threatPressure = max(landRisk, navalRisk) may be biased.
This might be intentional, but it’s suspicious because you clearly intended symmetric logic.
✅ If symmetry intended, add something like:
Luaif mainPath ~= 'NAVAL' then    navalProjection = 0.2endShow more lines
(or whatever your actual semantics are).

2) “Soft” logic issues that cause unstable Eco/Assist outcomes
These aren’t “bugs”, but they explain why you keep getting “too little eco” or “too little assist”.
2.1 You’re doing sequential allocation with mismatched clamps
In Section 7:

You compute economyUpgradeSpend from leftover and excessAllocation
Then compute engineerAssistRatio from “what remains” plus excessAllocation
But you clamp assist to leftover, not leftoverAfterEco:

LuaengineerAssistRatio = clamp(targetedAssist, assistMin, leftover)Show more lines
You later clamp it again to leftoverAfterEco after tempering, so you do “fix it”, but the intermediate state can be way off and then scaled down, causing swings.
✅ Better clamp target directly to the feasible remainder:
LuaengineerAssistRatio = clamp(targetedAssist, assistMin, leftoverAfterEco)Show more lines
This single change reduces oscillation.

2.2 Your minimums can consume too much of leftover (especially ecoMin)
This is a big one:
Lualocal ecoMin = highestPhase > 1 and (leftover * 0.3) or (leftover * 0.05)local assistMin = (leftover * 0.1)Show more lines
At phase > 1, ecoMin alone consumes 30% of leftover, and assistMin consumes 10%. If leftover is small (because productionAllocation is high), you’ve effectively hard-coded:

“Eco must take a big bite”
“Assist must exist but can’t ever grow much unless leftover is large”

This is exactly the pattern you describe: either eco dominates the leftover, or assist gets squeezed.
✅ Stronger pattern is: absolute floors (small constants) + weighted split of the remaining leftover.

2.3 ExcessAllocation is double-counted and biases eco/assist in odd ways
You do:
LuatargetedEco = (leftover * 0.5) + (excessAllocation * 0.4)...targetedAssist = leftoverAfterEco + (excessAllocation * 0.6)Show more lines
But note:

leftoverAfterEco already depends on the eco decision
excessAllocation comes from unit domain clamps, not “eco needs”
you’re effectively treating excessAllocation as “extra budget” twice

Then you scale down if eco+assist > leftover. This makes the eventual ratio dependent on the order of operations and clamp collisions.
✅ Better approach: treat leftover as a single pot, compute weights, allocate once.

3) Recommended: a more stable Eco vs Assist allocator
Design goal
Allocate leftover between Eco and Assist using:

floors (minimum viable spend for both)
weights derived from signals
one-pass split (no sequential clamp chaos)
tempering that transfers budget rather than destroying it

This gives you a dial to tune (“ecoWeight vs assistWeight”) rather than endlessly fiddling min/max clamps.

4) Drop-in replacement for Sections 7 & 8 (minimal disruption)
What this changes

Replace the sequential “Eco first, Assist second” with a weighted split.
Use small absolute floors, not % floors.
Replace the “nudge subtracts assist” with “nudge transfers assist → eco”, keeping totals consistent.


This is written to be a minimal patch that keeps the rest of your function intact.

Lua------------------------------------------------------------------------ 7) ECO & ASSIST REDISTRIBUTION (WEIGHTED ONE-PASS SPLIT)----------------------------------------------------------------------local totalUnitAllocation = newLand + newAir + newNavallocal leftover = math.max(0, 1.0 - totalUnitAllocation)-- Absolute floors (stable even when leftover is small)-- Tune these: they are in ratio-space (0..1)local ecoFloor    = 0.02local assistFloor = 0.03-- Absolute ceilings so neither can run awaylocal ecoCeil = 0.45-- Signals (keep them simple + interpretable)local storageMass = self:GetEconomyStored('MASS') or 0local massTrend = (self.EconomyOverTimeCurrent and self.EconomyOverTimeCurrent.MassTrendOverTime) or 0-- Normalize trend into roughly [0..1] “good eco health”local trendNorm = clamp(0.5 + safeDiv(massTrend, math.max(1, totalIncome), 0) * 0.5, 0, 1)-- Eco desire increases with phase, positive trend, stored mass, expansion pressure, and “freed” excessAllocationlocal phaseNorm = clamp((highestPhase - 1) / 2, 0, 1)  -- phase 1->0, phase 3->1local storageNorm = clamp(storageMass / 200, 0, 1)local ecoDesire =    0.35 * phaseNorm +    0.25 * trendNorm +    0.20 * storageNorm +    0.20 * expansionPressure +    0.30 * clamp(excessAllocation, 0, 1)-- Assist desire increases with combinedPressure (threat/need), and decreases with strong eco trend-- (If you want the opposite, flip the sign on trendNorm contribution.)local assistDesire =    0.55 * combinedPressure +    0.20 * (1 - trendNorm) +    0.20 * clamp(excessAllocation, 0, 1)-- Strategy bump (kept)if brainIntel.PlayerStrategy and brainIntel.PlayerStrategy.T3AirRush then    assistDesire = assistDesire + 0.30end-- Convert desires to a share; add epsilon for safetylocal denom = ecoDesire + assistDesire + 0.0001local ecoShare = ecoDesire / denom-- Allocate oncelocal ecoTarget = leftover * ecoShareeconomyUpgradeSpend = clamp(ecoTarget, math.min(ecoFloor, leftover), math.min(ecoCeil, leftover))-- Remainder to assist (primary guarantee)local remaining = math.max(0, leftover - economyUpgradeSpend)engineerAssistRatio = clamp(remaining, math.min(assistFloor, remaining), remaining)------------------------------------------------------------------------ 8) CONSTRUCTION / ECO HEALTH TEMPERING (TRANSFER, DON'T DESTROY)----------------------------------------------------------------------local assistConsumption = self.EngineerAssistManagerCurrentConsumption or 0local spend = (self.cmanager and self.cmanager.categoryspend and self.cmanager.categoryspend.eng) or {}local totalEngSpend = (spend.T1 or 0) + (spend.T2 or 0) + (spend.T3 or 0) + (spend.com or 0)local constructionRatio = safeDiv(math.max(0, totalEngSpend - assistConsumption), math.max(1, totalIncome), 0)-- If constructionRatio is high, shift some assist -> eco (not below floor)local shift = clamp(constructionRatio * 0.15, 0, 0.15)  -- tune 0.15local maxShiftFromAssist = math.max(0, engineerAssistRatio - math.min(assistFloor, engineerAssistRatio))local actualShift = math.min(shift, maxShiftFromAssist)engineerAssistRatio = engineerAssistRatio - actualShifteconomyUpgradeSpend = clamp(economyUpgradeSpend + actualShift, math.min(ecoFloor, leftover), math.min(ecoCeil, leftover))-- Final safety scale (should rarely trigger now)local combined = economyUpgradeSpend + engineerAssistRatioif combined > leftover and leftover > 0 then    local scale = leftover / combined    economyUpgradeSpend = economyUpgradeSpend * scale    engineerAssistRatio = engineerAssistRatio * scaleendShow more lines
Why this will “feel” better

If leftover is tiny, both still get something (via absolute floors).
If conditions call for eco (good trend, higher phase, expansion pressure), eco naturally rises.
If conditions call for assist (high pressure, bad eco trend), assist naturally rises.
The “construction nudge” no longer deletes value; it moves it.

That last point is huge for stability.

5) Small, high-value fixes even if you keep your current splitter
If you don’t want to swap logic yet, at minimum do these:
5.1 Clamp assist to leftoverAfterEco immediately
Replace:
LuaengineerAssistRatio = clamp(targetedAssist, assistMin, leftover)``Show more lines
with:
LuaengineerAssistRatio = clamp(targetedAssist, assistMin, leftoverAfterEco)Show more lines
5.2 Reduce ecoMin at higher phases (it’s too aggressive)
Instead of leftover * 0.3, go leftover * 0.10 (or use an absolute min).
5.3 Make the nudge transfer rather than subtract
Right now you do:
LuatemperedAssist = math.max(assistMin, engineerAssistRatio - nudgeValue)Show more lines
That permanently kills assist. Better:

subtract from assist
add to eco (up to max)


6) Other edge cases worth checking (not necessarily wrong)
6.1 minAllocation = 0.20 per domain can fight normalization
If only one factory domain exists, normalization fixes it, but it can make excessAllocation misleading because you “free” from dominance clamps then re-scale needs anyway. Not fatal, but watch it.
6.2 Caps in safe mode can exceed 1
caps = consumption / income might exceed 1 depending on how consumption is estimated. You may want:
Luacaps.Land = clamp(caps.Land, 0, 1)Show more lines
Not critical, but it keeps logic sane.

7) Suggested debugging: add these two logs (they will help tuning)
When tuning the split, you need to see the inputs to the split, not only outputs:
LuaLOG(string.format(  "RNGLOG_SPLIT_INPUT | leftover=%.2f excess=%.2f phase=%d trend=%.2f income=%.2f exp=%.2f threat=%.2f const=%.2f",  leftover, excessAllocation, highestPhase, massTrend, totalIncome, expansionPressure, combinedPressure, constructionRatio))Show more lines
and if you use the weighted split:
LuaLOG(string.format(  "RNGLOG_SPLIT_WEIGHTS | ecoDes=%.2f assistDes=%.2f ecoShare=%.2f eco=%.2f assist=%.2f",  ecoDesire, assistDesire, ecoShare, economyUpgradeSpend, engineerAssistRatio))Show more lines
These are the dials you’ll actually tune.


You’re describing the actual hard part correctly: you don’t want a “nice smooth allocator”, you want a system that:

Never starves unit production (map control is king).
Treats Assist as a luxury most of the time…
…but makes Assist a deliberate weapon when there’s a time-bound window (react, tech spike, punish, defend, break parity).
Avoids the classic failure modes:

Eco takes too much → production/tempo collapses (lose map).
Assist takes too much → you “feel good” short term but never scale income and stall later.



So the right answer is not “always split leftover proportionally”. The right answer is: a baseline split + a gated “assist burst” mechanism + a stable eco floor + a rule that production wins first.
Below is a structured review of your function (math/logic), and then a concrete rework of just the Eco/Assist part that respects your constraints.

A) Quick correctness audit (math/logic errors + risky behaviors)
A1) Logging bugs (these matter while tuning)
You have copy/paste mistakes:
LuaLOG(... AirGap ..., landGap, ...)LOG(... NavalGap ..., landGap, ...)Show more lines
Should be airGap and navalGap. If you’re tuning based on those logs you will absolutely chase ghosts.
Also in Section 6 you log self.ProductionRatios.Land before you assign it in Section 9. That “Final” is last-loop value. Use newLand there.
✅ These don’t change behavior, but they directly harm tuning.

A2) Inconsistent phase variable
You compute highestPhase locally, but use brainIntel.HighestPhase in the eco bonus. If those diverge, you get contradictory phase scaling.
✅ Use the local highestPhase consistently.

A3) navalProjection is dead
You compute it and then never change it. If intentional, fine; if not, it biases threatPressure toward naval risk always being “full strength”.

A4) “Dominance clamp” + “throughput clamp” + normalization can create surprising side effects
You:

compute desired ratios with caps/mins
normalize into productionAllocation
then clamp again via factory throughput caps (Section 6)
then compute leftover

This is OK, but it means excessAllocation is a mix of:

“dominance clamp freed money”
“throughput clamp freed money”

Those are different reasons and should not be treated the same when distributing between eco vs assist. More on that below.

B) Why your Eco vs Assist allocator oscillates / feels “never right”
B1) The allocator is sequential and clamp-heavy
You pick eco, then compute assist from remainder, then temper assist, then scale back if they exceed leftover.
This makes outcomes depend heavily on clamp collisions and ordering.
B2) You treat excessAllocation as “extra budget” without knowing its origin
If excess came from throughput clamp, that means “we literally can’t spend it on units due to factory consumption limits”. That’s a great time to spend on eco upgrades (or build more factories/expand).
If excess came from dominance clamp, that means “we’re safe on that domain”. That might be a good time to spend on eco or it might be a good time to spend on assist to hit a timing.
Right now it’s blended, so you sometimes shove too much into one side.
B3) Your “nudge” fights your stated intent
You currently reduce assist when constructionRatio is high. But constructionRatio being high usually means “we are in a growth/build window”. If assist is meant to be a weapon during windows, that nudge is counterproductive.
If the real intent was “don’t oversubscribe engineers when they’re already busy,” then the correct mechanism is cap assist or transfer assist→eco (not subtract it and lose tempo).

C) What you actually want: Baseline + Burst (not constant balancing)
Given your clarified philosophy:

Production wins first (already handled by productionAllocation logic).
Eco upgrades should take a steady baseline from leftover (so you scale).
Assist should be:

small baseline most of the time
plus bursts when conditions justify it



That’s the missing abstraction: Assist is not a continuous “share” — it’s a mode.

D) A better allocator that matches your design goals (minimal disruption)
Step 1: Split excessAllocation into two types (optional but high value)
In Section 5 and Section 6, track excess separately:

excessFromDominance
excessFromCaps

Right now you have just excessAllocation.
Why it matters:

excessFromCaps strongly implies “units can’t spend it” → favor eco upgrades (and/or expansion infra).
excessFromDominance implies “units don’t need it” → can be eco or assist depending on opportunity.

If you don’t want extra variables, skip this and still apply the burst logic below. But if you do this, your allocator becomes much more rational.

Step 2: Implement Baseline + Burst in Section 7 (drop-in logic)
Here’s the concept (not a massive refactor):

Compute leftover
Allocate Eco baseline (steady, phase + trend based)
Allocate Assist baseline (small)
If an “opportunity window” is detected, transfer some Eco → Assist (burst), but never below eco floor
Never exceed leftover

Opportunity window signals (practical, not perfect)
You want assist bursts when:

High threat pressure (react quickly)
Timing opportunity (enemy weak, you can push tech/production quickly)
Stabilization needed (energy/mass trend bad but fixable by accelerated builds)
Tech transition (phase bump, or HQ upgrade queued, etc.) — if you have that signal elsewhere, use it.

You already have some of these:

combinedPressure
massTrend
storage (mass/energy)
maybe self.EcoManager has stall flags (if available)

Concrete burst mechanism (the key idea)
Assist burst should be a bounded transfer from eco spend, not a free growth that steals from unit production (since unit production is already prioritized).

E) Suggested Section 7+8 rewrite (small, targeted, and tunable)
This is intentionally incremental: it doesn’t change your production math; only the eco/assist split.

----------------------------------------------------------------------
-- 7) ECO & ASSIST REDISTRIBUTION (BASELINE + BURST)
----------------------------------------------------------------------
local totalUnitAllocation = newLand + newAir + newNaval
local leftover = math.max(0, 1.0 - totalUnitAllocation)

-- Floors: keep them absolute and small so they behave even when leftover is tiny
local ecoFloorAbs    = 0.02
local assistFloorAbs = 0.02

-- Ceilings
local ecoCeilAbs     = 0.45
local assistCeilAbs  = 0.40  -- assist is a weapon, but still bounded

-- Compute a stable eco baseline target (phase/trend/storage)
local storageMass = self:GetEconomyStored('MASS') or 0
local massTrend = (self.EconomyOverTimeCurrent and self.EconomyOverTimeCurrent.MassTrendOverTime) or 0

local phaseNorm   = clamp((highestPhase - 1) / 2, 0, 1)        -- 1->0, 3->1
local storageNorm = clamp(storageMass / 200, 0, 1)             -- 0..200 -> 0..1
local trendNorm   = clamp(0.5 + safeDiv(massTrend, math.max(1, totalIncome), 0) * 0.5, 0, 1)

-- Baseline eco: wants to rise later game + when trend/storage are good + when expansion pressure exists
local ecoBaselineShare =
    clamp( 0.25 + (0.20 * phaseNorm) + (0.15 * trendNorm) + (0.10 * storageNorm) + (0.20 * expansionPressure), 0.15, 0.60)

-- Baseline assist: small by default (luxury)
local assistBaselineShare = 0.10

-- Turn shares into targets within leftover
local ecoTarget    = leftover * ecoBaselineShare
local assistTarget = leftover * assistBaselineShare

-- Apply floors/ceilings safely
local ecoMin = math.min(ecoFloorAbs, leftover)
local assistMin = math.min(assistFloorAbs, leftover)

economyUpgradeSpend  = clamp(ecoTarget, ecoMin, math.min(ecoCeilAbs, leftover))
local remainingAfterEco = math.max(0, leftover - economyUpgradeSpend)
engineerAssistRatio = clamp(assistTarget, assistMin, math.min(assistCeilAbs, remainingAfterEco))

-- Now the BURST: transfer eco -> assist when a time-bound opportunity exists
-- Opportunity heuristic (tune thresholds):
local isThreatWindow = combinedPressure > 0.55
local isStallWindow  = massTrend < -0.8  -- adjust based on your economy units
local isTimingWindow = (combinedPressure > 0.35 and trendNorm > 0.55 and phaseNorm < 0.6) -- early/mid push window

local burstWanted = (isThreatWindow or isStallWindow or isTimingWindow)

if burstWanted and leftover > 0 then
    -- Burst size depends on pressure; bounded to prevent eco collapse
    local burst = clamp(0.05 + (combinedPressure * 0.10), 0.05, 0.18)

    -- burst is taken from eco, but never below ecoMin
    local canTake = math.max(0, economyUpgradeSpend - ecoMin)
    local take = math.min(burst, canTake)

    economyUpgradeSpend = economyUpgradeSpend - take
    engineerAssistRatio = clamp(engineerAssistRatio + take, assistMin, math.min(assistCeilAbs, leftover - economyUpgradeSpend))
end

----------------------------------------------------------------------
-- 8) TEMPERING (CAP/TRANSFER; DO NOT DELETE ASSIST)
----------------------------------------------------------------------
-- If engineers are already heavily constructing, cap additional assist growth
-- (avoids runaway engineer congestion without killing tempo)
local assistConsumption = self.EngineerAssistManagerCurrentConsumption or 0
local spend = (self.cmanager and self.cmanager.categoryspend and self.cmanager.categoryspend.eng) or {}
local totalEngSpend = (spend.T1 or 0) + (spend.T2 or 0) + (spend.T3 or 0) + (spend.com or 0)
local constructionRatio = safeDiv(math.max(0, totalEngSpend - assistConsumption), math.max(1, totalIncome), 0)

-- If construction is already extremely high, shift a little assist back to eco (not below assistMin)
if constructionRatio > 0.75 then
    local shift = math.min(0.05, math.max(0, engineerAssistRatio - assistMin))
    engineerAssistRatio = engineerAssistRatio - shift
    economyUpgradeSpend = clamp(economyUpgradeSpend + shift, ecoMin, math.min(ecoCeilAbs, leftover))
end

-- Final safety scale
local combined = economyUpgradeSpend + engineerAssistRatio
if combined > leftover and leftover > 0 then
    local scale = leftover / combined
    economyUpgradeSpend = economyUpgradeSpend * scale
    engineerAssistRatio = engineerAssistRatio * scale
end

Why this matches your philosophy

Production is still paramount: it already took its share first.
Eco upgrades get a stable baseline (so you don’t fall behind economically).
Assist is baseline low (luxury)…
…but becomes a bounded weapon when pressure/opportunity triggers.
The burst is a transfer (eco → assist), so you don’t accidentally violate the “leftover pot”.

This tends to “feel right” because Assist stops being a constant tug-of-war and becomes a tactical lever.

F) One more important improvement: make Assist bursts explicitly time-bound (hysteresis)
Right now your logic will flicker if combinedPressure hovers around a threshold.
Add a small state variable on self:

self.AssistBurstTicksRemaining

Example:

If burstWanted becomes true → set to e.g. 6 cycles
Each tick, decrement
While > 0, keep burst active even if signal drops slightly

That creates human-like commitment (“we decided to hit a timing, so we follow through for ~3 minutes”).
This is often the difference between “AI dithers” and “AI spikes”.

G) If you want, I can also rationalize the “excessAllocation” usage
Right now you use excessAllocation heavily in eco/assist distribution, but it’s a mixed signal.
If you implement excessFromCaps vs excessFromDominance, the rule becomes:

excessFromCaps → primarily eco upgrades / expansion infra (since units literally can’t use it)
excessFromDominance → candidate for assist bursts (timing pushes) or eco if no window

That alone reduces the “either too little eco or too little assist” frustration because you stop treating all excess as identical.

Two targeted questions (so I can tune the burst trigger correctly)


What is the most reliable indicator in your system that there is a time-bound opportunity?

Example: enemy threat dip, scout intel “enemy teching”, enemy base exposed, etc.
If you already have an “opportunity flag” in BrainIntel/IntelManager, we should drive bursts from that instead of heuristics.



Do you have (or can you cheaply add) an “eco stall” boolean in EcoManager?

Mass stall + energy stall detection is usually better than raw massTrend thresholds.



If you answer those, I can give you a very tight burst trigger that behaves predictably and doesn’t require constant coefficient fiddling.