Type: WorldRoadGraph


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRoadGraph
	System.Void Dispose()

		if (constant5 != 0)

		    .Dispose()

		    .Dispose()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRoadGraph
	static System.Boolean TryGetBusStopPosition(ProjectM.Terrain.WorldRoadGraph worldRoadGraph, ProjectM.Terrain.BusStopId busStopId, Unity.Mathematics.float3& worldPosition)
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32> busStops = worldRoadGraph.BusStops

		if (constant6 != 0)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        ProjectM.Terrain.WorldRoadGraphBlob value = .Value

		        ProjectM.Terrain.WorldRoadGraphBlob/Node item = value.Item
		          = item.
		        worldPosition.z = value
		        return True
		    endif
            
		    ulong local9 = 0
		    worldPosition.x = local9
		    worldPosition.z = local9
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRoadGraph
	static System.Boolean TryGetBusStop(ProjectM.Terrain.WorldRoadGraph worldRoadGraph, ProjectM.Terrain.BusStopId busStopId, ProjectM.Terrain.WorldRoadGraph/BusStopData& busStopData)
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32> busStops = worldRoadGraph.BusStops

		if (constant6 != 0)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        ProjectM.Terrain.WorldRoadGraphBlob value = .Value

		        ProjectM.Terrain.WorldRoadGraphBlob/Node item = value.Item
		          = item.
		        busStopData. = value
		        Unity.Mathematics.quaternion rotation = item.Rotation
		        busStopData.Rotation = rotation
		        System.Single patrolWaitDuration = item.PatrolWaitDuration
		        busStopData.WaitDuration = patrolWaitDuration
		        return True
		    endif
            
		    ulong local11 = 0
		    busStopData.Position = local11
		    busStopData. = local11
		    busStopData. = local11
		    busStopData. = local11
		    return local11


