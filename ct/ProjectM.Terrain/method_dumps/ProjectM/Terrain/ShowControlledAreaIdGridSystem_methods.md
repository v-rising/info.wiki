Type: ShowControlledAreaIdGridSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowControlledAreaIdGridSystem
	System.Void OnCreateDrawGridSystem()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.EntityQuery drawQuery = .GetDrawQuery()
		this._DrawGridQuery = constant14
		this. = 1
		ProjectM.TileShaderSettings default = ProjectM.TileShaderSettings.Default
		this. = default
		  = .
		this. = 
		  = .
		this. = constant21
		this. = 1048576000
		this. = local6

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._EditorTerrainInstanceAccessor = constant25
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowControlledAreaIdGridSystem
	System.Void OnDestroyDrawGridSystem()

		.Dispose()

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)

		    .Dispose()
		endif
        

		System.Boolean isCreated2 = .IsCreated

		if (isCreated2 == False)
            goto INSN_182A22040
        endif

		.Dispose()

		INSN_182A22040:
		ulong local3 = 0
		this._CachedChunkRoadGraph = local3
		this._CachedRoadTypes = local3
		this. = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowControlledAreaIdGridSystem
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
		Unity.Collections.NativeHashMap`2<System.Byte,ProjectM.Terrain.RoadTypeSettings> local11 = this._CachedRoadTypes
		ProjectM.Terrain.ChunkRoadGraph local12 = this._CachedChunkRoadGraph

		ProjectM.DrawTileGridJob`1<ProjectM.Terrain.ShowControllableAreaGrid> local13 = base.CreateDrawGridJob()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowControlledAreaIdGridSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ShowControlledAreaIdGridSystem
	System.Void OnCreateForCompiler()

		base.OnCreateForCompiler()
		return


