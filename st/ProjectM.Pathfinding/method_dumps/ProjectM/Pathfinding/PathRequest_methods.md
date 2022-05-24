Type: PathRequest


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequest
	static ProjectM.Pathfinding.PathRequest Create(Unity.Mathematics.float2 start, System.Single agentMapCollisionRadius, ProjectM.Pathfinding.TerrainData agentTerrainPreferences, System.Int32 maxExpansions, System.Boolean useSmoothing, ProjectM.Pathfinding.PathfindingSolver solver, Unity.Entities.Entity entity)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile(start) //(float2 pos)

		[instruction error - managed method being called is null]
		  = maxExpansions.
		//UNKNOWN CLASS OFFSET READ HERE
		start.x = 
		start. = 
		start. = agentMapCollisionRadius
		start. = 
		start. = agentMapCollisionRadius
		return start



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathRequest
	static ProjectM.Pathfinding.PathRequest Create(Unity.Mathematics.float2 start, Unity.Mathematics.float2 end, System.Single agentMapCollisionRadius, System.Int32 maxExpansions)
		ulong local5 = 0

		start.Set(local5, {'1' (constant value of type System.Byte)}) //(TerrainType terrainType, Byte value)
		local5 += 1

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile(start) //(float2 pos)

		Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.WorldToTile(start) //(float2 pos)

		[instruction error - managed method being called is null]
		start.x = agentMapCollisionRadius
		start. = agentMapCollisionRadius
		start. = int22
		start. = agentMapCollisionRadius
		start. = int22
		return start


