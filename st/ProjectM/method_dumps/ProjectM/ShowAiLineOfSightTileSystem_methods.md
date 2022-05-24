Type: ShowAiLineOfSightTileSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiLineOfSightTileSystem
	System.Void OnCreateDrawGridSystem()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.EntityQuery drawQuery = .GetDrawQuery()
		this._DrawQuery = constant12
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiLineOfSightTileSystem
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

	Declaring Type: ProjectM.ShowAiLineOfSightTileSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiLineOfSightTileSystem
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


