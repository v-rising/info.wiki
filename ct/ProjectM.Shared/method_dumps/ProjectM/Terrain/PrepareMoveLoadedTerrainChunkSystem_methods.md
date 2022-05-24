Type: PrepareMoveLoadedTerrainChunkSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PrepareMoveLoadedTerrainChunkSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainTag>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._TerrainQuery = constant15
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.TerrainChunkShared>()
		local4[0] = componentType2

		[instruction error - managed method being called is null]
		this._TerrainChunkSharedQuery = constant21

		base.RequireSingletonForUpdate<ProjectM.Terrain.LoadTerrainChunkRequest>()

		base.RequireSingletonForUpdate<ProjectM.LoadToTargetWorld>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PrepareMoveLoadedTerrainChunkSystem
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PrepareMoveLoadedTerrainChunkSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Terrain.LoadTerrainChunkRequest singleton = .GetSingleton<ProjectM.Terrain.LoadTerrainChunkRequest>()
		  = singleton.

		ProjectM.LoadToTargetWorld singleton2 = .GetSingleton<ProjectM.LoadToTargetWorld>()

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _TerrainChunkSharedQuery = this._TerrainChunkSharedQuery

		.SetSharedComponentData<ProjectM.Terrain.TerrainChunkShared>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if (constant23 != 0)

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		     += local14
		    ulong local25 = 0

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Terrain.ChunkSceneId componentData = .GetComponentData<ProjectM.Terrain.ChunkSceneId>()
		    ProjectM.Terrain.ChunkSceneType sceneType = componentData.SceneType

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean = .AddComponentData<ProjectM.Terrain.ProcessChunkTask>()
		    throw new System.MissingMethodException()

		    if (local14 != 0)
                goto INSN_182BCBB1D
            endif
		    return
		    System.Exception exception = new System.Exception()

		    exception..ctor("Multiple Terrains in SubScene! If we want to support this we need to write some code.") //(String message)
		endif
        
		System.Exception exception2 = new System.Exception()

		exception2..ctor("No Terrains in Terrain SubScene! Where did you go? Is the Terrain object disabled in the Scene?") //(String message)

		INSN_182BCBB1D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PrepareMoveLoadedTerrainChunkSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PrepareMoveLoadedTerrainChunkSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.LoadTerrainChunkRequest>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadTerrainChunkRequest_8 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LoadToTargetWorld>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadToTargetWorld_9 = constant19
		return
		throw new System.NullReferenceException()


