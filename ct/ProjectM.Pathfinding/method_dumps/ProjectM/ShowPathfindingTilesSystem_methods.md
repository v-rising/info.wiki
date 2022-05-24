Type: ShowPathfindingTilesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingTilesSystem
	System.Void OnCreateDrawGridSystem()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.EntityQuery drawQuery = .GetDrawQuery()
		this._DrawQuery = constant26
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingTilesSystem
	System.Void OnUpdateDrawGridSystem()
		ProjectM.Terrain.TerrainManager local1 = this._TerrainManager
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Terrain.TerrainChunkLookup local4 = .GetChunksAsync()
		ulong local5 = 0

		Unity.Jobs.JobHandle local6 = .Dependency
		ulong local7 = 0

		[instruction error - managed method being called is null]
		ulong local9 = 0

		base.set_Dependency()
		ulong local11 = 0

		ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly local12 = ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly.FromSystem(this) //(SystemBase system)
		  = local12.
		  = local12.
		System.Int32 local13 = local12.Two.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingTilesSystem
	System.Void .ctor()

		if (constant1 == 0)
		endif
        

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingTilesSystem
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


