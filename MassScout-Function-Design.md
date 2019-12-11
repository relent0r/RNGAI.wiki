Add StartLocation/MassLocation PlatoonData property to AirScoutingAIRNG plan.

Take existing BuildScoutLocations and modify to suit.

Get Army Spawns as per original and get radius from position.

Get mass marker locations.

Remove army mass markers within 30 radius of mainbase.

Insert into LowPri InterestList



local scoutLocations = {}

local massLocations = RUtils.AIGetMassMarkerLocations(aiBrain, true)
        
            for _, start in startLocations do
                markersStartPos = AIUtils.AIGetMarkersAroundLocation(aiBrain, 'Mass', start, 30)
                for _, marker in markersStartPos do
                    LOG('Start Mass Marker ..'..repr(marker))
                    table.insert(startPosMarkers, marker)
                end
            end
            for k, massMarker in massLocations do
                for c, startMarker in startPosMarkers do
                    if massMarker.Position == startMarker.Position then
                        LOG('Removing Mass Marker Position : '..repr(massMarker.Position))
                        table.remove(massLocations, k)
                    end
                end
            end
            for k, massMarker in massLocations do
                LOG('Inserting Mass Marker Position : '..repr(massMarker.Position))
                table.insert(aiBrain.InterestList.LowPriority,
                        {
                            Position = massMarker.Position,
                            LastScouted = 0,
                        }
                    )
            end

Get mass markers with nil economy threat and add to scout locations.(what about antiair threat?)

Callback for mass raiders if threat detected while scouting? maybe the future. * This won't work because this runs right at the start of the game. It doesn't run again from what I've seen. Actually this can work. Because the Scout platoon itself can perform this callback when it finds threats.

