Type: ApproachPathfindingSolver


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.ApproachPathfindingSolver
	ProjectM.Pathfinding.PathfindingSolverResult Solve(Unity.Mathematics.int2 startPos, ProjectM.Pathfinding.PathfindingTerrain terrain, ProjectM.Pathfinding.TerrainData agentTerrainData, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer, System.Int32 maxExpansions)
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 184
		System.Int32 local9 = startPos.x
		local9 -= constant18
		startPos -= constant18
		System.Int32 local10 = startPos.x
		if (local10 <= startPos) System.Int32 local11 = startPos.x
		if (local9 >= local11) local9 = local11
		System.Int64 local12 = 0xFA0
		System.Int64 local13 = 2
		System.Single local14 =  * -0.58599997
		System.Single local15 = local14 * 1.05

		startPos..ctor()
		System.Int64 local16 = 1000
		System.Int64 local17 = 2

		startPos..ctor()
		System.Int64 local18 = 1000
		System.Int64 local19 = 2

		startPos..ctor()
		ulong local20 = 0

		startPos.Push(local18, local15) //(T value, Single weight)
		System.Int32 local21 = terrain.FilledSegments.m_Length
		  = terrain.
		startPos.x = constant23
		  = terrain.
		startPos. = 
		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement2> local22 = terrain.RawTerrainAccessor.Two
		startPos. = constant23
		  = terrain.
		startPos. = local22



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.ApproachPathfindingSolver
	System.Single CalculateHeuristic(Unity.Mathematics.int2 start, Unity.Mathematics.int2 end)
		System.Int32 local3 = start.x
		local3 -= end
		start -= end
		System.Int32 local4 = start.x
		if (local4 <= start) System.Int32 local5 = start.x
		if (local3 >= local5) local3 = local5
		System.Single local6 =  * -0.58599997
		System.Single local7 = local6 * 1.05
		return local7


