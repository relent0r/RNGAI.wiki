Pull apart to figure how we switch enemies

`function GetRandomEnemyPos(aiBrain)
    for k, v in ArmyBrains do
        if IsEnemy(aiBrain:GetArmyIndex(), v:GetArmyIndex()) and not v:IsDefeated() then
            if v:GetArmyStartPos() then
                local ePos = v:GetArmyStartPos()
                return ePos[1], ePos[3]
            end
        end
    end
    return false
end`