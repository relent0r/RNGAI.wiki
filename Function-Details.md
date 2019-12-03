Pull apart to figure how we switch enemies

`PriorityFunction = function(self, aiBrain)`
            `local returnval = 1`
            `local enemies = 0`
            `local allies = 0`
            `for k,v in ArmyBrains do`
                `if not v.Result == "defeat" and not ArmyIsCivilian(v:GetArmyIndex()) and IsEnemy(v:GetArmyIndex(), aiBrain:GetArmyIndex()) then`
                    `enemies = enemies + 1`
                `elseif not v.Result == "defeat" and not ArmyIsCivilian(v:GetArmyIndex()) and IsAlly(v:GetArmyIndex(), aiBrain:GetArmyIndex()) then`
                    `allies = allies + 1`
                `end`
            `end`

            `local ratio = allies / enemies`

            `local gtime = GetGameTimeSeconds()`

            `returnval = 75 + (ratio * 5) - (gtime * .004)`
            `return returnval`
        `end,`