So the problematic midpoint zone can fall through the cracks because it is:

not directly frontline
not strongly enemy-close
not strongly home-close
maybe not high income
adjacent to enemy structure, but only gets a small flat bump
weakly defended, but that fact is not scored

local stagingPressureValue = RUtils.GetZoneStagingPressureValue(self, v,

stagingPressureValue * weightTable.control.stagingPressureWeight

GetZoneStagingPressureValue = function(intelmanager, zone, enemyArmyIndex)
    local enemyProjection = 0
    local friendlyCoverage = zone.friendlyantisurfacethreat or 0
    local enemyStructure = zone.enemystructurethreat or 0
    local enemySurface = zone.enemyantisurfacethreat or 0

    enemyProjection = enemyProjection + enemyStructure + enemySurface

    if zone.edges then
        for _, edge in zone.edges do
            local neighbor = edge.zone
            if neighbor then
                enemyProjection = enemyProjection +
                    ((neighbor.enemystructurethreat or 0) * 0.75) +
                    ((neighbor.enemyantisurfacethreat or 0) * 0.5)

                friendlyCoverage = friendlyCoverage +
                    ((neighbor.friendlyantisurfacethreat or 0) * 0.4)
            end
        end
    end

    local deficit = enemyProjection - friendlyCoverage

    if deficit <= 0 then
        return 0
    end

    -- Normalize into a rough 0-1-ish range. Tune denominator.
    return math.min(1.0, deficit / 50)
end