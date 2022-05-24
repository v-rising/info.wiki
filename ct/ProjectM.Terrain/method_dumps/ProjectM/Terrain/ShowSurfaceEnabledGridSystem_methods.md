Type: ShowSurfaceEnabledGridSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowSurfaceEnabledGridSystem
	System.Void OnCreateDrawGridSystem()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainSurfaceManager orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.Terrain.TerrainSurfaceManager>()
		this._TerrainSurfaceManager = orCreateSystem2

		Unity.Entities.EntityQuery drawQuery = .GetDrawQuery()
		this._DrawGridQuery = constant17
		this. = 1
		ProjectM.TileShaderSettings default = ProjectM.TileShaderSettings.Default
		this. = default
		  = .
		this. = 
		  = .
		this. = constant24
		this. = 1056964608
		this. = local8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowSurfaceEnabledGridSystem
	System.Void OnUpdateDrawGridSystem()
		ulong local1 = 0
		ulong local2 = 0
		System.Int64 local3 = 136
		ProjectM.Terrain.TerrainSurfaceManager local4 = this._TerrainSurfaceManager
		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkSurfaceData> local5 = local4._SurfaceDatas
		System.Int64 local6 = 1

		..ctor()

		if ( > 0)
		    ulong local8 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowSurfaceEnabledGridSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowSurfaceEnabledGridSystem
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


