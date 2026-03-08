AdjustEconomicAllocation = function(self)
    coroutine.yield(50)

    -- Small helpers
    local function clamp(x, lo, hi)
        if x < lo then return lo end
        if x > hi then return hi end
        return x
    end

    local function safeDiv(num, den, fallback)
        if den and den ~= 0 then return num / den end
        return fallback or 0
    end

    while self.Status ~= 'Defeat' do
        coroutine.yield(30)

        ----------------------------------------------------------------------
        -- 1) INITIALIZATION & CONTEXT
        ----------------------------------------------------------------------
        local brainIntel = self.BrainIntel
        local myThreat = brainIntel.SelfThreat or {}
        local enemyThreat = (self.EnemyIntel and self.EnemyIntel.EnemyThreatCurrent) or {}

        local totalIncome = (self.cmanager and self.cmanager.income and self.cmanager.income.r and self.cmanager.income.r.m) or 0
        local highestPhase = math.max(brainIntel.LandPhase or 0, brainIntel.AirPhase or 0, brainIntel.NavalPhase or 0)
        local ignoreZoneControl = not brainIntel.PlayerRole.AirPlayer and not brainIntel.PlayerRole.ExperimentalPlayer

        -- Factory capabilities
        local sm = import('/mods/RNGAI/lua/StructureManagement/StructureManager.lua').GetStructureManager(self)
        local smFactories = sm and sm.Factories or {}

        local function hasFactory(domain)
            local d = smFactories[domain]
            if not d then return false end
            return ((d[1] and d[1].Total or 0) > 0)
                or ((d[2] and d[2].Total or 0) > 0)
                or ((d[3] and d[3].Total or 0) > 0)
        end

        local hasLandProduction  = hasFactory('LAND')
        local hasAirProduction   = hasFactory('AIR')
        local hasNavalProduction = hasFactory('NAVAL')

        ----------------------------------------------------------------------
        -- 2) ECONOMY & ASSIST BASELINE
        ----------------------------------------------------------------------
        local economyUpgradeSpend = self.EconomyUpgradeSpendDefault or 0.05
        local engineerAssistRatio = self.EngineerAssistRatioDefault or 0.05

        -- Strategy/Phase bonuses
        if (brainIntel.HighestPhase or 0) > 1 then
            local storageMass = self:GetEconomyStored('MASS') or 0
            local massTrend = (self.EconomyOverTimeCurrent and self.EconomyOverTimeCurrent.MassTrendOverTime) or 0
            if massTrend > -1.0 or storageMass > 50 then
                economyUpgradeSpend = economyUpgradeSpend + (0.03 * (brainIntel.HighestPhase or 0))
            end
        end

        if brainIntel.PlayerStrategy and brainIntel.PlayerStrategy.T3AirRush then
            engineerAssistRatio = engineerAssistRatio + 0.2
        end

        -- Role-based overrides
        local minAllocation = 0.20
        local maxShiftLandRatio, maxShiftAirRatio, maxShiftNavalRatio = 0.75, 0.75, 0.75

        if brainIntel.PlayerRole.SpamPlayer then
            maxShiftLandRatio = 0.80
            economyUpgradeSpend = 0.05
            engineerAssistRatio = 0.05
        elseif (brainIntel.PlayerZoneControl or 1.0) < 0.70 and highestPhase < 2 and not ignoreZoneControl then
            economyUpgradeSpend = 0.05
            engineerAssistRatio = 0.05
        end

        -- Tactical greed should affect the *local* economy spend (not self.* mid-loop)
        if self.EcoManager and self.EcoManager.TacticalGreedAllowed and not brainIntel.PlayerRole.SpamPlayer then
            economyUpgradeSpend = economyUpgradeSpend * 1.5
        end

        ----------------------------------------------------------------------
        -- 3) BIAS & MAP CONTEXT
        ----------------------------------------------------------------------
        local isNavalMap = false
        if (self.MapWaterRatio or 0) > 0.50 then
            local currentEnemy = self:GetCurrentEnemy()
            if currentEnemy and self.CanPathToEnemyRNG then
                local ownIdx = self:GetArmyIndex()
                local enemyIdx = currentEnemy:GetArmyIndex()
                local mainPath = self.CanPathToEnemyRNG[ownIdx]
                    and self.CanPathToEnemyRNG[ownIdx][enemyIdx]
                    and self.CanPathToEnemyRNG[ownIdx][enemyIdx]['MAIN']

                local labelCount = brainIntel.NavalBaseLabelCount or 0
                if mainPath and mainPath ~= 'LAND' and labelCount > 0 then
                    isNavalMap = true
                end
            end
        end

        local playerBiases = {
            Default   = { Land = 1.0, Air = 1.0, Naval = 1.0 },
            Land      = { Land = 1.5, Air = 0.8, Naval = 0.7 },
            Air       = { Land = 0.7, Air = 1.5, Naval = 0.8 },
            Naval     = { Land = 0.7, Air = 0.8, Naval = 1.5 },
            ChokePoint= { Land = 0.3, Air = 1.0, Naval = 1.0 },
        }

        local currentBias =
            (brainIntel.PlayerRole.AirPlayer and playerBiases.Air)
            or (brainIntel.PlayerRole.SpamPlayer and playerBiases.Land)
            or (isNavalMap and playerBiases.Naval)
            or ((self.EnemyIntel and self.EnemyIntel.ChokeFlag) and playerBiases.ChokePoint)
            or playerBiases.Default

        local navalBiasMultiplier = (self.IntelManager and self.IntelManager.NavalFocusSafe) and 1.75 or 1.0
        local threatFactorThreshold = 1.4

        ----------------------------------------------------------------------
        -- 4) PRESSURE MODEL -> DYNAMIC PRODUCTION BUDGET
        ----------------------------------------------------------------------
        local landGap  = (enemyThreat.Land or 0)    - ((myThreat.LandNow or 0)    + (myThreat.AllyLandThreat or 0))
        local airGap   = (enemyThreat.AntiAir or 0) - ((myThreat.AntiAirNow or 0) + (myThreat.AllyAntiAirThreat or 0))
        local navalGap = (enemyThreat.Naval or 0)   - ((myThreat.NavalNow or 0)   + (myThreat.AllyNavalThreat or 0))

        -- Pressure factor in [0..1]
        local zone = brainIntel.PlayerZoneControl or 1.0
        local controlFactor = clamp((0.70 - zone) / 0.40, 0, 1)
        local threatFactor  = clamp(safeDiv(landGap, math.max(1, (enemyThreat.Land or 0)), 0), 0, 1)
        local combinedPressure = math.max(controlFactor, threatFactor)

        local minProd, maxProd = 0.65, 0.90
        local productionAllocation = minProd + (combinedPressure * (maxProd - minProd))

        -- High pressure disables capacity clamps to “signal expansion”
        local isHighPressure = combinedPressure > 0.50

        ----------------------------------------------------------------------
        -- 5) DOMAIN RATIOS (DESIRE -> DOMINANCE CLAMP -> NORMALIZE)
        ----------------------------------------------------------------------
        local excessAllocation = 0

        local defaultLand  = (self.DefaultProductionRatios and self.DefaultProductionRatios.Land)  or 0
        local defaultAir   = (self.DefaultProductionRatios and self.DefaultProductionRatios.Air)   or 0
        local defaultNaval = (self.DefaultProductionRatios and self.DefaultProductionRatios.Naval) or 0

        local landTotalThreat  = math.max(1, (enemyThreat.Land or 0)    + (myThreat.LandNow or 0)    + (myThreat.AllyLandThreat or 0))
        local airTotalThreat   = math.max(1, (enemyThreat.AntiAir or 0) + (myThreat.AntiAirNow or 0) + (myThreat.AllyAntiAirThreat or 0))
        local navalTotalThreat = math.max(1, (enemyThreat.Naval or 0)   + (myThreat.NavalNow or 0)   + (myThreat.AllyNavalThreat or 0))

        -- Compute desired ratios (before normalization)
        local desiredLand, desiredAir, desiredNaval = 0, 0, 0

        if hasLandProduction then
            local normalized = defaultLand * productionAllocation
            local shift = (landGap > 0) and (landGap / landTotalThreat) or 0
            desiredLand = math.max(minAllocation, math.min(normalized + (shift * maxShiftLandRatio * currentBias.Land), maxShiftLandRatio))

            -- Dominance clamp -> frees excess when safe
            if ((myThreat.LandNow or 0) + (myThreat.AllyLandThreat or 0)) > ((enemyThreat.Land or 0) * threatFactorThreshold) and not isHighPressure then
                excessAllocation = excessAllocation + math.max(0, desiredLand - minAllocation)
                desiredLand = minAllocation
            end
        end

        if hasAirProduction then
            local normalized = defaultAir * productionAllocation
            local shift = (airGap > 0) and (airGap / airTotalThreat) or 0
            desiredAir = math.max(minAllocation, math.min(normalized + (shift * maxShiftAirRatio * currentBias.Air), maxShiftAirRatio))

            -- As requested: compare dominance against enemyThreat.AntiAir (not enemyThreat.Air)
            if ((myThreat.AntiAirNow or 0) + (myThreat.AllyAntiAirThreat or 0)) > ((enemyThreat.AntiAir or 0) * threatFactorThreshold) and not isHighPressure then
                excessAllocation = excessAllocation + math.max(0, desiredAir - minAllocation)
                desiredAir = minAllocation
            end
        end

        if hasNavalProduction then
            local normalized = defaultNaval * productionAllocation
            local shift = (navalGap > 0) and (navalGap / navalTotalThreat) or 0
            desiredNaval = math.max(minAllocation, math.min(normalized + (shift * maxShiftNavalRatio * currentBias.Naval * navalBiasMultiplier), maxShiftNavalRatio))

            if ((myThreat.NavalNow or 0) + (myThreat.AllyNavalThreat or 0)) > ((enemyThreat.Naval or 0) * threatFactorThreshold) and not isHighPressure then
                excessAllocation = excessAllocation + math.max(0, desiredNaval - minAllocation)
                desiredNaval = minAllocation
            end
        end

        -- Normalize within productionAllocation
        local newLand, newAir, newNaval = desiredLand, desiredAir, desiredNaval
        local totalUnitNeeds = newLand + newAir + newNaval

        if totalUnitNeeds > 0 then
            local normFactor = productionAllocation / totalUnitNeeds
            newLand  = newLand  * normFactor
            newAir   = newAir   * normFactor
            newNaval = newNaval * normFactor
        end

        ----------------------------------------------------------------------
        -- 6) THROUGHPUT CLAMPING (SAFE MODE ONLY)
        ----------------------------------------------------------------------
        if totalIncome > 0 and not isHighPressure and self.EcoManager then
            local caps = {
                Land  = safeDiv(self.EcoManager.ApproxLandFactoryMassConsumption or 0, totalIncome, 0),
                Air   = safeDiv(self.EcoManager.ApproxAirFactoryMassConsumption or 0, totalIncome, 0),
                Naval = safeDiv(self.EcoManager.ApproxNavalFactoryMassConsumption or 0, totalIncome, 0),
            }

            if newLand > caps.Land then
                excessAllocation = excessAllocation + (newLand - caps.Land)
                newLand = caps.Land
            end
            if newAir > caps.Air then
                excessAllocation = excessAllocation + (newAir - caps.Air)
                newAir = caps.Air
            end
            if newNaval > caps.Naval then
                excessAllocation = excessAllocation + (newNaval - caps.Naval)
                newNaval = caps.Naval
            end
        end

        ----------------------------------------------------------------------
        -- 7) ECO & ASSIST REDISTRIBUTION (BUDGET-SAFE)
        ----------------------------------------------------------------------
        local totalUnitAllocation = newLand + newAir + newNaval
        local leftover = math.max(0, 1.0 - totalUnitAllocation)

        -- Eco allowance computed from leftover (cannot exceed leftover)
        local extractorValues = self.EcoManager and self.EcoManager.ExtractorValues
        local maxEcoAlloc = 0
        if extractorValues and extractorValues.TECH1 and extractorValues.TECH2 then
            maxEcoAlloc =
                (extractorValues.TECH1.TeamValue or 0) * (extractorValues.TECH1.ConsumptionValue or 0)
              + (extractorValues.TECH2.TeamValue or 0) * (extractorValues.TECH2.ConsumptionValue or 0)
        end

        local baseEcoAllowance = math.min(leftover, math.max(0.12, leftover * 0.4))
        local ecoMaxByMex = (maxEcoAlloc > 0 and totalIncome > 0) and (maxEcoAlloc / totalIncome) or 0.45
        local economyUpgradeSpendMax = math.min(leftover, 0.45, ecoMaxByMex)

        local ecoMin = math.min(0.02, leftover)
        local preNudgeEco = economyUpgradeSpend
        local targetedEco = baseEcoAllowance + (excessAllocation * 0.5)

        economyUpgradeSpend = clamp(targetedEco, ecoMin, economyUpgradeSpendMax)

        -- Reduce excess by how much we increased eco relative to starting baseline (optional)
        local ecoDelta = math.max(0, economyUpgradeSpend - preNudgeEco)
        excessAllocation = math.max(0, excessAllocation - ecoDelta)

        -- Assist uses remaining leftover after eco
        local leftoverAfterEco = math.max(0, leftover - economyUpgradeSpend)

        local assistMin = math.min(0.02, leftoverAfterEco)
        local assistMax = math.min(0.60, leftoverAfterEco)

        local baseAssistAllowance = leftoverAfterEco
        local newAssist = baseAssistAllowance + excessAllocation
        engineerAssistRatio = clamp(newAssist, assistMin, assistMax)

        ----------------------------------------------------------------------
        -- 8) CONSTRUCTION / ECO HEALTH TEMPERING (ASSIST)
        ----------------------------------------------------------------------
        local massTrend = (self.EconomyOverTimeCurrent and self.EconomyOverTimeCurrent.MassTrendOverTime) or 0
        local storageMass = GetEconomyStored(self, 'MASS') or 0

        local trendFactor = clamp(1 + safeDiv(massTrend, math.max(1, totalIncome), 0), 0.3, 1.5)

        local drainTime = (massTrend < 0 and storageMass > 0) and (storageMass / -massTrend) or 999999
        local storageFactor = (drainTime < 60) and math.max(0.3, 0.5 + (drainTime / 120)) or 1.0

        local assistConsumption = self.EngineerAssistManagerCurrentConsumption or 0
        local spend = (self.cmanager and self.cmanager.categoryspend and self.cmanager.categoryspend.eng) or {}
        local totalEngSpend = (spend.T1 or 0) + (spend.T2 or 0) + (spend.T3 or 0) + (spend.com or 0)

        local constructionRatio = safeDiv(math.max(0, totalEngSpend - assistConsumption), math.max(1, totalIncome), 0)

        -- Assist nudge down if already spending heavily on construction
        engineerAssistRatio = math.max(assistMin, engineerAssistRatio - (constructionRatio * 0.2))

        -- Apply eco health multiplier
        local ecoHealth = clamp(trendFactor * storageFactor, 0.3, 1.5)
        engineerAssistRatio = engineerAssistRatio * ecoHealth

        -- Final budget safety: do not exceed leftoverAfterEco
        if engineerAssistRatio > leftoverAfterEco then
            engineerAssistRatio = leftoverAfterEco
        end

        ----------------------------------------------------------------------
        -- 9) FINAL ASSIGNMENT & BASE DISTRIBUTION
        ----------------------------------------------------------------------
        self.ProductionRatios.Land = newLand
        self.ProductionRatios.Air = newAir
        self.ProductionRatios.Naval = newNaval
        self.EngineerAssistRatio = engineerAssistRatio
        self.EconomyUpgradeSpend = economyUpgradeSpend

        -- Logging (kept)
        LOG(string.format('RNGLOG: Pressure=%0.2f | Units=%0.2f | ProdAlloc=%0.2f | Leftover=%0.2f',
            combinedPressure, totalUnitAllocation, productionAllocation, leftover))
        LOG(string.format('RNGLOG_ECO: UnitClaim=%.2f | Eco=%.2f | Assist=%.2f | Excess=%.2f',
            totalUnitAllocation, economyUpgradeSpend, engineerAssistRatio, excessAllocation))

        LOG(string.format("AI: %s | Time: %s | Income: %.2f",
            tostring(self.Nickname), tostring(GetGameTimeSeconds()), totalIncome))
        LOG(string.format("Ratios - Land: %.2f, Air: %.2f, Naval: %.2f, Assist: %.2f, Eco: %.2f",
            newLand, newAir, newNaval, engineerAssistRatio, economyUpgradeSpend))
        LOG(string.format("OBTP_SQUEEZE | ProdAlloc: %.2f | EcoSpend: %.2f | LandWanted: %.2f",
            productionAllocation, economyUpgradeSpend, newLand))

        -- Distribute Land ratio to bases (same approach, condensed)
        local totalWeightedNeed = 0
        for _, v in self.BuilderManagers do
            local fmgr = v.FactoryManager
            if fmgr.LocationActive and (fmgr.LandBuildRate or 0) > 0 then
                totalWeightedNeed = totalWeightedNeed + (fmgr.LandBuildRate * (fmgr.ProductionModifier or 1.0))
            end
        end

        for _, v in self.BuilderManagers do
            local fmgr = v.FactoryManager
            if fmgr.LocationActive and totalWeightedNeed > 0 then
                local w = (fmgr.LandBuildRate * (fmgr.ProductionModifier or 1.0))
                fmgr.BaseLandRatio = (w / totalWeightedNeed) * newLand
            else
                fmgr.BaseLandRatio = 0
            end
        end
    end
end,
``