Type: PathfindingTileUpdateSystem_WriteOtherSizes


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteOtherSizes
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.DirtyTileBoundsManager orCreateSystem = world.GetOrCreateSystem<ProjectM.DirtyTileBoundsManager>()
		this._DirtyTileBoundsManager = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteOtherSizes
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.Pathfinding.PathfindingTerrainDataBuffers local3 = ProjectM.Pathfinding.PathfindingTerrainDataBuffers.FromSystem()
		ProjectM.Terrain.TerrainManager local4 = this._TerrainManager
		  = local3.
		  = local3.
		System.Int32 local5 = local3.Two.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteOtherSizes
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteOtherSizes
	System.Void OnCreateForCompiler()

		base..ctor()
		return


