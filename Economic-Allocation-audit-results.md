excessAllocation is double-spent

You do this:

local additionalEconomyRatio = excessAllocation * 0.5
local newEconomySpend = economyUpgradeSpend + additionalEconomyRatio

Then later:
local newAssistRatio = engineerAssistRatio + excessAllocation

Why this is wrong
You allocated 50% of excess to economy, but you never removed that 50% from excessAllocation, so assist still receives the full original amount.
That means the same “freed” budget is being spent twice.

Likely intended fix
After allocating some excess to economy, reduce the pool:

local economyShare = excessAllocation * 0.5
local assistShare = excessAllocation - economyShare

Production ratios can exceed max while their “excess” is redistributed

You do:

if newLandRatio > landMaxRatio then
    local excessRatio = newLandRatio - landMaxRatio
    excessAllocation = excessAllocation + excessRatio
end

But you do not do:
newLandRatio = landMaxRatio

Same for air and naval.
Why this is wrong
You are treating the excess as “available to reallocate”, but the unit category ratio still remains above the cap.
So you effectively:

keep the original high production request
and reassign its excess elsewhere

Again: double counting.
Fix
Clamp it when excess is detected:

if newLandRatio > landMaxRatio then
    local excessRatio = newLandRatio - landMaxRatio
    excessAllocation = excessAllocation + excessRatio
    newLandRatio = landMaxRatio
end

Same for air and naval.
self.EconomyUpgradeSpend vs local economyUpgradeSpend are out of sync

This function uses both a local variable and an instance field for the same concept:
local economyUpgradeSpend = self.EconomyUpgradeSpendDefault or 0.05


if self.EcoManager.TacticalGreedAllowed and not self.BrainIntel.PlayerRole.SpamPlayer then
    self.EconomyUpgradeSpend = self.EconomyUpgradeSpendDefault * 1.5
else
    self.EconomyUpgradeSpend = self.EconomyUpgradeSpendDefault
end

Then later:

economyUpgradeSpendMax = math.min(self.EconomyUpgradeSpend, maxEconomyAllocation / totalIncome)

Then later again the function uses economyUpgradeSpend (local), not self.EconomyUpgradeSpend.
Why this is bad
You now have two different truths for economy budget:

the local working value
the object state value

These can diverge depending on:

phase-based increases
rush increases
tactical greed
spam player reset
low zone control reset

This is very likely causing “weird” behaviour where logs and actual decisions don’t line up.
Fix
Pick one authoritative variable for the calculation pass.
Best pattern:

use locals for all computation
assign to self.* only once at the end

For example:

local economyUpgradeSpend = self.EconomyUpgradeSpendDefault or 0.05
-- all logic updates this local
...
self.EconomyUpgradeSpend = economyUpgradeSpend
Do not mix field and local during calculation.

Assist budget is not reserved from production budget













