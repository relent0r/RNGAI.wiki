
Duplicate keys

spamEconomyUpgradeSpend = 0.05,
spamEngineerAssistRatio = 0.05,
spamEconomyUpgradeSpend = 0.12,
spamEngineerAssistRatio = 0.08,


mainPath ~= 'LAND' is wrong when mainPath is nil

self.EconomyAllocation is still assumed to exist

highestPhase inconsistency is still there


Floors can still prevent the final squeeze from actually fitting under 1.0
You now do the right thing in this order:

scale eco/assist by trendFactor
calculate totalDemand
proportionally squeeze eco/assist if totalDemand > 1.0

That part is good.
But inside the squeeze you still do:
LuaeconomyUpgradeSpend = math.max(ecoFloor, economyUpgradeSpend * scale)engineerAssistRatio = math.max(assistFloor, engineerAssistRatio * scale)Show more lines
Why this is still a problem
If there genuinely isn’t enough room left for both floors, math.max(...) can keep them above what the budget can support.
So this can still leave:
Plain Textunits + construction + eco + assist > 1.0``Show more lines
even after the “final squeeze”.
This is a design decision you should make explicitly
You need to decide whether ecoFloor / assistFloor are:
Soft floors
Only apply when budget permits.
Hard floors
Must always be preserved, which means production may need to be cut further.
Right now the code treats them as hard floors without always reclaiming enough budget to honor them safely.
That’s still a logic risk.


landIntent is now dead



Air still affects domain mix, but not global production pressure
Air pressure can change how you spend production, but not how much total production budget you want.
That may be intentional — but if enemy air dominance is strategically critical, this may underreact globally.
I’d call this a design gap to decide, not a confirmed bug.

Air dominance clamp is asymmetrical with land/naval
That means air gets clamped whenever you are dominant, regardless of local projected air danger.
Maybe intentional, maybe not — but it’s asymmetrical enough that I’d revalidate it.

storageNorm is still calculated but unused


Default fallback still uses “spam” settings as generic defaults

local economyUpgradeSpend = self.EconomyUpgradeSpendDefault or cfg.spamEconomyUpgradeSpend
local engineerAssistRatio = self.EngineerAssistRatioDefault or cfg.spamEngineerAssistRati






















