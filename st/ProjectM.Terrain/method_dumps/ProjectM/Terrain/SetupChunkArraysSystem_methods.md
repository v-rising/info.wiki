Type: SetupChunkArraysSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupChunkArraysSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.Terrain.ProcessChunkTask>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupChunkArraysSystem
	System.Void OnUpdate()

		ProjectM.Terrain.ProcessChunkTask singleton = .GetSingleton<ProjectM.Terrain.ProcessChunkTask>()
		  = singleton.
		this._SingletonEntityQuery_ProcessChunkTask_2 = constant7
		  = singleton.
		this._SingletonEntityQuery_ProcessChunkTask_2 = 
		  = singleton.
		this._SingletonEntityQuery_ProcessChunkTask_2 = constant7
		Unity.Mathematics.float4x4 localTransformationMatrix = singleton.LocalTransformationMatrix
		this._SingletonEntityQuery_ProcessChunkTask_2 = 
		Unity.Mathematics.float4 float4 = singleton.LocalTransformationMatrix.c1
		this._SingletonEntityQuery_ProcessChunkTask_2 = localTransformationMatrix
		Unity.Mathematics.float4 float42 = singleton.LocalTransformationMatrix.c2
		this._SingletonEntityQuery_ProcessChunkTask_2 = float4
		ProjectM.Terrain.TerrainChunk terrainChunk = singleton.TerrainChunk
		this._SingletonEntityQuery_ProcessChunkTask_2 = float42
		Unity.Mathematics.float4 float43 = singleton.LocalTransformationMatrix.c3
		this._SingletonEntityQuery_ProcessChunkTask_2 = float43
		Unity.Mathematics.int2 int2 = singleton.ChunkWorldBounds.Max
		this._SingletonEntityQuery_ProcessChunkTask_2 = terrainChunk
		ProjectM.Terrain.OrthogonalRotation chunkRotation = singleton.ChunkRotation
		ProjectM.Terrain.ChunkSceneType sceneType = singleton.ChunkId.SceneType
		this._SingletonEntityQuery_ProcessChunkTask_2 = int2
		this._SingletonEntityQuery_ProcessChunkTask_2 = chunkRotation
		this._SingletonEntityQuery_ProcessChunkTask_2 = sceneType
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.

		Unity.Entities.EntityManager entityManager = base.EntityManager

		if ( == 0)

		    System.Boolean boolean = .RemoveComponent<ProjectM.Terrain.SurfaceControlColors>()

		    System.Boolean boolean2 = .RemoveComponent<ProjectM.Terrain.SurfaceControlIndexes>()

		    System.Boolean boolean3 = .RemoveComponent<ProjectM.Terrain.ChunkBaseTerrainHeights>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceFluffAllowance> dynamicBuffer = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.SurfaceFluffAllowance>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkTerrainHeights> dynamicBuffer2 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.ChunkTerrainHeights>()
		endif
        

		if ( == 0)
            goto INSN_18110FFFE
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathfindingTerrainDataElement1> dynamicBuffer3 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Pathfinding.PathfindingTerrainDataElement1>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathfindingTerrainDataElement2> dynamicBuffer4 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Pathfinding.PathfindingTerrainDataElement2>()

		INSN_18110FFFE:

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkTileCollision> dynamicBuffer5 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.ChunkTileCollision>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkLineOfSight> dynamicBuffer6 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.ChunkLineOfSight>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkGameplayHeights> dynamicBuffer7 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.ChunkGameplayHeights>()

		if ( == 0)
            goto INSN_18111007C
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceTypeElement> dynamicBuffer8 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.SurfaceTypeElement>()

		INSN_18111007C:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupChunkArraysSystem
	static System.Void AttachTileArrays(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity terrainEntity, ProjectM.Terrain.ChunkSceneId chunkSceneId, System.Boolean targetsServer, System.Boolean targetsClient)

		if ( == 0)

		    System.Boolean boolean = .RemoveComponent<ProjectM.Terrain.SurfaceControlColors>(terrainEntity) //(Entity entity)

		    System.Boolean boolean2 = .RemoveComponent<ProjectM.Terrain.SurfaceControlIndexes>(terrainEntity) //(Entity entity)

		    System.Boolean boolean3 = .RemoveComponent<ProjectM.Terrain.ChunkBaseTerrainHeights>(terrainEntity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceFluffAllowance> dynamicBuffer = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.SurfaceFluffAllowance>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkTerrainHeights> dynamicBuffer2 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.ChunkTerrainHeights>()
		endif
        

		if (targetsServer == False)
            goto INSN_18110FA97
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathfindingTerrainDataElement1> dynamicBuffer3 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Pathfinding.PathfindingTerrainDataElement1>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathfindingTerrainDataElement2> dynamicBuffer4 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Pathfinding.PathfindingTerrainDataElement2>()

		INSN_18110FA97:
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		if (sceneType != constant34)
            goto INSN_18110FB1F
        endif

		if (sceneType == constant34)
            goto INSN_18110FAFF
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkTileCollision> dynamicBuffer5 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.ChunkTileCollision>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkLineOfSight> dynamicBuffer6 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.ChunkLineOfSight>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkGameplayHeights> dynamicBuffer7 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.ChunkGameplayHeights>()

		INSN_18110FAFF:

		if ( == 0)
            goto INSN_18110FB1F
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.SurfaceTypeElement> dynamicBuffer8 = ProjectM.Terrain.SetupChunkArraysSystem.AddTileSizedBuffer<ProjectM.Terrain.SurfaceTypeElement>()

		INSN_18110FB1F:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupChunkArraysSystem
	static Unity.Entities.DynamicBuffer`1<T> AddTileSizedBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity chunkEntity)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		.ResizeUninitialized(0x19000) //(Int32 length)
		  = local2.

		Unity.Collections.NativeArray`1<T> local4 = .AsNativeArray()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupChunkArraysSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupChunkArraysSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.ProcessChunkTask>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ProcessChunkTask_2 = constant12
		return
		throw new System.NullReferenceException()


