Type: PathfindingSolver


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSolver
	ProjectM.Pathfinding.PathfindingSolverResult Solve(Unity.Mathematics.int2 start, ProjectM.Pathfinding.PathfindingTerrain terrain, ProjectM.Pathfinding.TerrainData agentTerrainData, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer, System.Int32 maxExpansions)

		if (constant1 == 0)
		      = terrain.
		    System.Byte local7 = agentTerrainData._B4
		    System.Int32 local8 = terrain.FilledSegments.m_Length
		      = terrain.
		    Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement2> local9 = terrain.RawTerrainAccessor.Two
		      = terrain.



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSolver
	static ProjectM.Pathfinding.PathfindingSolver Approach(Unity.Mathematics.int2 target)
		ulong local1 = 0
		target.x = local1
		return target



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSolver
	static ProjectM.Pathfinding.PathfindingSolver Avoid(Unity.Mathematics.int2 target, System.Single targetDistance)
		target.x = local3
		return target


