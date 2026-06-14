
Duplicate keys


spamEconomyUpgradeSpend = 0.05,
spamEngineerAssistRatio = 0.05,
spamEconomyUpgradeSpend = 0.12,
spamEngineerAssistRatio = 0.08


phaseNormDivisor = 2.0,
trendNormOffset = 0.5,
phaseNormDivisor = 3.0,
trendNormOffset = 0.4,


ecoExpansionWeight = 0.20,
ecoExpansionWeight = 0.35,


Stale

LOG(string.format("RNGLOG_EXPANSION_AUDIT | Intent: %.2f | Cap: %.2f | Final: %.2f", landIntent, currentCapMass, self.ProductionRatios.Land))

***

You still have the stale debug log bug in throughput clamping
You still log this:
LuaLOG(string.format("RNGLOG_EXPANSION_AUDIT | Intent: %.2f | Cap: %.2f | Final: %.2f", landIntent, currentCapMass, self.ProductionRatios.Land))Show more lines
At that point, self.ProductionRatios.Land has not yet been updated for this loop.
Final assignment only happens later:
Luaself.ProductionRatios.Land = newLand``Show more lines
Result
That log line is still printing the previous iteration’s value, not the current final post-clamp land ratio.
Fix
Use newLand instead of self.ProductionRatios.Land.


Final budget can still exceed available economy after trend scaling
This is probably the most important remaining logic issue.
Current flow
In Section 8, you do:

compute totalDemand
if totalDemand > 1.0, scale eco/assist down
then apply trendFactor
then compute leftoverAfterEco

Luaif totalDemand > 1.0 then    ...    economyUpgradeSpend = math.max(ecoFloor, economyUpgradeSpend * scale)    engineerAssistRatio = math.max(assistFloor, engineerAssistRatio * scale)endeconomyUpgradeSpend = clamp(economyUpgradeSpend * trendFactor, ecoFloor, maxEcoSpend)engineerAssistRatio = clamp(engineerAssistRatio * trendFactor, assistFloor, maxAssistSpend)``Show more lines
Why this is a problem
You scale eco/assist down to fit, but then you multiply them back up with trendFactor.
There is no second final cap pass after trend scaling.
So even if you fixed total demand, the trend scaling can re-break it.
That means
You can end the loop with:
Plain Textunits + actual construction + eco + assist > 1.0Show more lines
even though you already had a safety step.
Best fix
After applying trendFactor, do one last hard-budget clamp / proportional scale.


***

assistFloor / ecoFloor can force oversubscription when there is no room
Related to the above, but distinct.
You enforce floors like this:
LuaeconomyUpgradeSpend = clamp(..., ecoFloor, maxEcoSpend)engineerAssistRatio = clamp(..., assistFloor, maxAssistSpend)Show more lines
and during scaling:
LuaeconomyUpgradeSpend = math.max(ecoFloor, economyUpgradeSpend * scale)engineerAssistRatio = math.max(assistFloor, engineerAssistRatio * scale)``Show more lines
Why this matters
If:

production is high
actual construction is already high
total income is under pressure

then there may simply not be enough room left for both eco and assist floors.
In that case, the floors themselves can force total demand above 1.0.
This is a design decision you should make explicitly
Either:
Option A — floors are soft
They apply only when budget exists.
Option B — floors are hard
Then you need to allow production to shrink further to make room.
Right now the code is treating them like hard floors, but without always reclaiming enough from production to honor them safely.

***

5) Inactive bases are no longer zeroed out — likely a regression
This one is easy to miss and I’d call it a real behavioural bug.
In your earlier version, inactive bases were explicitly reset:
Luaelse    fmgr.BaseLandRatio, fmgr.BaseAirRatio, fmgr.BaseNavalRatio = 0, 0, 0endShow more lines
In the current version, that else is gone.
Now you do:
Luafor _, v in self.BuilderManagers do    local fmgr = v.FactoryManager    if fmgr.LocationActive then        ...        fmgr.BaseLandRatio = ...        fmgr.BaseAirRatio = ...        fmgr.BaseNavalRatio = ...    endendShow more lines
Why this matters
If a base was active on a previous loop and later becomes inactive, its old ratios may remain stale.
That can create hard-to-explain behaviour where a dead/inactive base still appears to “want” budget.
Fix
Put the zeroing branch back.

***

brainIntel.HighestPhase vs local highestPhase is still inconsistent
You compute:
Lualocal highestPhase = math.max(brainIntel.LandPhase or 1, brainIntel.AirPhase or 1, brainIntel.NavalPhase or 1)Show more lines
But later still use:
Luaif (brainIntel.HighestPhase or 0) > cfg.phaseUpgradeThreshold then    economyUpgradeSpend = economyUpgradeSpend + (cfg.phaseUpgradeSpendFactor * (brainIntel.HighestPhase or 0))endShow more lines
Why this matters
You still have two sources of truth:

highestPhase
brainIntel.HighestPhase

If they ever diverge, your economy phase scaling becomes inconsistent with the rest of the function.
Fix
Use highestPhase everywhere within this function.

***


storageNorm is calculated but never used
You calculate:
Lualocal storageNorm = clamp(massStored / cfg.storageNormDivisor, 0, 1)Show more lines
but never use it.
Meaning
This is either:

dead tuning scaffolding, or
a partially removed idea

Either way, it will confuse tuning because it looks important but currently does nothing.

***

basePressure and zoneCount are dead variables
These are harmless, but they’re clutter:
Lualocal basePressure = math.max(threatPressure, expansionPressure)Show more lines
never used.
Lualocal zoneShow more lines
only incremented, never used.
These are strong signs the logic has had layers added and removed without cleanup.

***

Air is still semantically “anti-air” but logged as “air”
You still do:
Lualocal airGap = (enemyThreat.AntiAir or 0) - ((myThreat.AntiAirNow or 0) + (myThreat.AllyAntiAirThreat or 0))Show more lines
and then log:
LuaRawEnemyAirMyAirShow more lines
Why this matters
Even if intentional, the naming is misleading.
That’s exactly the sort of thing that causes later tuning mistakes because someone thinks they’re adjusting air power response when they’re actually adjusting anti-air coverage logic.
At minimum, rename the logs/comments to reflect what’s really being measured.

***

Unconditional logs were left in outside the debug guard
These two lines are unconditional:
LuaLOG(string.format("RNGLOG_DOM_CLAMP ..."))LOG(string.format("RNGLOG_ASSIST_CONFLICT ..."))Show more lines
Why this matters
If cfg.debugEnabled is meant to control economic logging, these should be under the same guard.
Otherwise you’ve got tuning logs always enabled regardless of config.
That is very likely accidental.

***

Default fallback uses “spam” values as generic defaults
You do:
Lualocal economyUpgradeSpend = self.EconomyUpgradeSpendDefault or cfg.spamEconomyUpgradeSpendlocal engineerAssistRatio = self.EngineerAssistRatioDefault or cfg.spamEngineerAssistRatioShow more lines
Why this is questionable
“Spam” values are role/override settings, not clean generic defaults.
Semantically, these should probably be something like:

defaultEconomyUpgradeSpend
defaultEngineerAssistRatio

and spam should be its own override only.
Right now the fallback naming is misleading even if the values happen to be okay.

***

navalProjection is still effectively static
You configured it, which is fine, but right now:
Lualocal navalProjection = cfg.projectionDefaultNavalShow more lines
and it never changes.
That means you’ve parameterized it, but not actually made naval projection context-sensitive the way land projection is.
Not a bug — just incomplete symmetry.



***
productionAllocation can still be held up by minProd
This one is subtle.
You now do:
LuaproductionAllocation = math.max(minProd, productionAllocation - excessAllocation)Show more lines
That is much better than before.
But if the purpose of dominance clamping is to genuinely free budget for eco/assist, minProd can still stop production from falling as far as the freed amount implies.
That may be totally intentional.
I just wouldn’t assume dominance always fully translates into eco/assist budget while minProd exists.


***

Documentation draft for your config map
Below is a markdown-ready documentation section you can paste into your repo docs.
I’ve written it as documentation rather than inline comments.

Economy Allocation Configuration
Purpose
The economy allocation configuration defines the tuning inputs used by AdjustEconomicAllocation.
It centralizes the AI’s economic decision-making into a single map so that production pressure, economy spend, engineer assist, threat response, and role-based behaviour can be tuned without repeatedly editing the core allocation logic.
The config is intended to be:

hot-swappable at runtime through self.EcoConfig
grouped by behaviour domain
safe to tune incrementally
separate from the control-flow implementation

If self.EcoConfig is not provided, the allocator falls back to the embedded default config.

Configuration model overview
The allocator uses the config in five broad stages:


Map and path context

Detects whether the map should be treated as naval-oriented
Adjusts land projection risk when direct land access is not available



Threat and local pressure analysis

Calculates threat gaps by domain
Evaluates local expansion/base pressure
Builds local claim pressure from factory capacity and nearby threats



Production budget sizing

Converts global pressure into a total production budget
Applies role-based and saturation-based overrides



Domain allocation

Splits production budget across land, air, and naval
Applies strategic biasing and dominance suppression



Economy and assist budgeting

Allocates remaining budget into economy upgrades and engineer assist
Applies construction pressure and trend-based tempering




Configuration groups
General controls
These settings control global debug behaviour and broad allocator sensitivity.


debugEnabled
Enables detailed economic logging.


threatFactorThreshold
Defines when the AI considers itself sufficiently dominant in a domain to reduce spending there.


brToMassFactor
Heuristic used to convert aggregate build rate into estimated mass consumption for local claim pressure.



Map and naval context
These keys affect how the AI interprets map topology and naval relevance.


mapWaterRatioThreshold
Minimum water ratio before a non-land main path is considered enough to classify the map as naval-significant.


navalFocusMultiplier
Extra naval weighting applied when naval focus is considered strategically safe.



Projection dampeners
Projection values describe how much enemy threat should count when direct engagement is constrained.


projectionDefaultLand
Standard land threat projection when movement is normal.


projectionDefaultNaval
Standard naval projection multiplier.


projectionStalledLand
Reduced land projection when enemy access is blocked by pathing or island separation.


projectionEnemyStructureLand
Increases projected land risk if the enemy has a structure foothold on the local island.


projectionEnemyUnitsLand
Increases projected land risk when only enemy units are present locally.



Threat differential weighting
These adjust the severity of threat-gap derived risk.


landGapWeight
Multiplier for land threat-gap derived risk.


navalGapWeight
Multiplier for naval threat-gap derived risk.


These are useful when one domain is proving too reactive or not reactive enough relative to raw threat differences.

Local threat divisors
These keys normalize localized threat values into a 0–1 style pressure scale.

landThreatDivisor
airThreatDivisor
navalThreatDivisor

Lower values make a domain react more aggressively to local danger.
Higher values make it less sensitive.

Expansion panic and structural pressure controls
These influence how much expansion pressure contributes to production demand.


expansionDampenerMin
Minimum dampening applied to non-main bases.


expansionDampenerFactor
Additional dampening contribution based on projected land risk.


gravityPressureDivisor
Normalization divisor for converting global economic gravity into expansion pressure.


localClaimsMaxClamp
Maximum amount by which accumulated local claims can reduce global expansion pressure.


These parameters are especially important when trying to stop overreaction from many small expansion bases.

Phase and strategy modifiers
These define when the allocator should lean harder into economy upgrades or engineer support.


phaseUpgradeThreshold
Minimum phase before phase-based economy upgrading kicks in.


phaseUpgradeMassTrendMin
Minimum allowed trend for phase-based eco upgrade expansion.


phaseUpgradeMassStoredMin
Stored mass threshold that can also unlock stronger economy investment.


phaseUpgradeSpendFactor
Additional economy spend granted per phase above threshold.


t3AirRushAssistBonus
Extra assist allocation granted during T3 air rush strategy.



Base domain allocations and shift ceilings
These control the minimum investment per production domain and maximum permitted shift.


minAllocation
Minimum domain allocation before normalization and dominance logic.


maxShiftLandDefault


maxShiftAirDefault


maxShiftNavalDefault
Domain-specific allocation ceilings under normal roles.


maxShiftLandSpam
Higher land cap used by spam-oriented roles.


These are the main tuning levers for how far the allocator can deviate from default production ratios.

Role and low-saturation overrides
These force more conservative eco/assist behaviour under specific strategic conditions.


spamEconomyUpgradeSpend


spamEngineerAssistRatio
Override values used for spam-player or low-saturation behaviour.


lowSatThreshold
Saturation threshold below which the allocator falls back to low-saturation behaviour.


lowSatPhaseThreshold
Phase limit for the low-saturation override path.


These settings are important for preventing the allocator from overcommitting to upgrades while basic expansion space still exists.

Production budget controls
These define the total envelope available for unit production.


minProdBudget
Lower bound of total production allocation.


maxProdBudget
Upper bound of total production allocation.


highPressureThreshold
Threshold used to classify conditions as high pressure.


These values shape how much economy can ever be redirected away from unit production.

Construction budget controls
These settings compare current engineering/construction activity against the desired construction budget profile.


targetConstRatioDefault
Default desired construction ratio.


targetConstRatioHighPressure
Reduced desired construction ratio during high pressure.


pressureHighThreshold
Threshold at which high-pressure construction targeting activates.


constRatioOverageMultiplier
Threshold multiplier used to mark the construction budget as blocked.


This group determines whether construction activity is treated as healthy, limited, or blocked.

Dominance and strategic shift controls
These influence when surplus military dominance should be converted into economy or assist budget.


landShiftFactor
Multiplier for land-gap-based shift pressure.


dominanceRiskThreshold
Maximum local risk that still allows dominance-based reduction of domain investment.


These help stop runaway overproduction in already-secure domains.

Normalization controls
These normalize phase, trend, and storage into weighted budget signals.

phaseNormDivisor
trendNormOffset
trendNormFactor
storageNormDivisor

These values shape how strongly tech phase, income trend, and stored mass influence economy spend decisions.

Budget weighting controls
These determine how remaining non-production budget is split between economy upgrades and engineer assists.

ecoBaseWeight
ecoPhaseWeight
ecoTrendWeight
ecoExpansionWeight
tacticalGreedMultiplier
assistBaseWeight
assistPressureWeight
weightSafetyBuffer

Higher economy weights push more leftover budget into economy upgrades.
Higher assist weights push more into engineer support and acceleration.

Redistribution controls
These define how freed production budget is redirected.


excessEcoFactor
Fraction of excess budget redirected into economy upgrading.


excessAssistFactor
Fraction of excess budget redirected into engineer assist.


These should normally sum to 1.0 if the intent is to fully redistribute the recovered budget.

Final clamp and trend controls
These affect the final tempering and scaling behaviour after the initial budget split.


trendFactorMin


trendFactorMax
Range used when applying economic trend scaling.


scaleFloor
Minimum scale allowed during oversubscription correction.


These are important safety controls and should be tuned carefully to avoid oscillation.

Spend caps and floors
These define hard or semi-hard bounds for economy and assist budgets.

maxEcoSpendPhase3
maxEcoSpendDefault
ecoFloorFactor
assistFloorFactor

These convert tech phase into economy and assist floors, helping preserve late-game economic progression and support budget.

Strategic bias matrix
The biases map defines multiplicative domain preferences for high-level roles and map states.
Available bias profiles are:

Default
Land
Air
Naval
ChokePoint

Each profile provides independent multipliers for:

Land
Air
Naval

These biases are applied during domain allocation and should be used for strategic identity, not raw safety correction.


***


Tuning guidance
Good first tuning targets
If beginning a tuning pass, the safest early candidates are:

minProdBudget
maxProdBudget
landShiftFactor
dominanceRiskThreshold
ecoExpansionWeight
assistPressureWeight
targetConstRatioDefault
targetConstRatioHighPressure

These have strong behavioural impact and are easier to reason about from logs.

Tune carefully
The following settings have high leverage and can cause instability if changed too aggressively:

threatFactorThreshold
localClaimsMaxClamp
phaseUpgradeSpendFactor
excessEcoFactor
excessAssistFactor
ecoFloorFactor
assistFloorFactor
scaleFloor

These values affect clamping, redistribution, and budget survivability under pressure.

Important implementation note
Before tuning begins, the config should be checked for duplicate keys.
Duplicate keys in the default config map silently override earlier values and can make tuning results misleading.


























