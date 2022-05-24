Type: ShowTileHeightsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowTileHeightsSystem
	System.Void OnCreateDrawGridSystem()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.EntityQuery drawQuery = .GetDrawQuery()
		this._DrawQuery = constant13
		this. = 1
		ProjectM.TileShaderSettings default = ProjectM.TileShaderSettings.Default
		this. = default
		  = .
		this. = 
		  = .
		this. = constant20
		this. = 1058642330
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowTileHeightsSystem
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

		ProjectM.DrawTileGridJob`1<TShowTileGrid> local11 = .CreateDrawGridJob()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowTileHeightsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowTileHeightsSystem
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


