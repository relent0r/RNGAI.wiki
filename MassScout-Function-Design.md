Add StartLocation/MassLocation PlatoonData property to AirScoutingAIRNG plan.

Take existing BuildScoutLocations and modify to suit.

Get Army Spawns as per original and get radius from position.

Get mass marker locations, don't scout mass markers that are within ally/enemy start location radius.

local scoutLocations = {}

markersStartPos = AIGetMarkersAroundLocation(aiBrain, mass, armyStart, 30)

for _, locMass in markers do

    for _, locStart in markerStartPos do

        if locMass.Position ~= locStart.Position then

            table.insert(scoutLocations, locMass)

        else

            LOG('Mass Marker too close to known start position')

        end

    end

end

Get mass markers with nil economy threat and add to scout locations.(what about antiair threat?)

Callback for mass raiders if threat detected while scouting? maybe the future.

