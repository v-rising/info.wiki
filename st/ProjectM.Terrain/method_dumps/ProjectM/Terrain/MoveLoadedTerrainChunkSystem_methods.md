Type: MoveLoadedTerrainChunkSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.ParentTerrain>()
		local2[0] = componentType
		ulong local5 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(local5, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_18110BFC7
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._ParentTerrainQuery = constant47
		Unity.Entities.EntityQueryDesc[] local8 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.TerrainChunk>()
		local9[0] = componentType2
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(27, local9) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_18110B193
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_18110BFF7
        endif

		INSN_18110B193:
		local8[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._TerrainChunkQuery = constant63
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.ChunkSceneId>()
		local15[0] = componentType3
		ulong local18 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc3 = SystemUtilities.CreateEntityQueryDesc(local18, local15) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc3 == 0)
            goto INSN_18110B247
        endif

		if (entityQueryDesc3 == 0)
            goto INSN_18110C027
        endif

		INSN_18110B247:
		local14[0] = entityQueryDesc3

		[instruction error - managed method being called is null]
		this._ChunkSceneIdQuery = constant78
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.WorldRenderBounds>()
		local22[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local22[1] = componentType5
		ulong local26 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc4 = SystemUtilities.CreateEntityQueryDesc(local26, local22) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc4 == 0)
            goto INSN_18110B315
        endif

		if (entityQueryDesc4 == 0)
            goto INSN_18110C067
        endif

		INSN_18110B315:
		local21[0] = entityQueryDesc4

		[instruction error - managed method being called is null]
		this._OffsetWorldRenderBoundsQuery = constant95
		Unity.Entities.EntityQueryDesc[] local29 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local30 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local30[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local30[1] = componentType7
		ulong local34 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc5 = SystemUtilities.CreateEntityQueryDesc(local34, local30) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc5 == 0)
            goto INSN_18110B3E3
        endif

		if (entityQueryDesc5 == 0)
            goto INSN_18110C0A7
        endif

		INSN_18110B3E3:
		local29[0] = entityQueryDesc5

		[instruction error - managed method being called is null]
		this._OffsetLocalToWorldQuery = constant112
		Unity.Entities.EntityQueryDesc[] local37 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		Unity.Entities.ComponentType[] local40 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local40[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local40[1] = componentType9
		entityQueryDesc6.All = local40
		Unity.Entities.ComponentType[] local43 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Parent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local43[0] = componentType10

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SkipSubsceneTranslation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local43[1] = componentType11
		entityQueryDesc6.None = local43

		if (componentType11 == 0)
            goto INSN_18110C107
        endif
		local37[0] = entityQueryDesc6

		[instruction error - managed method being called is null]
		this._OffsetTranslationQuery = constant144
		Unity.Entities.EntityQueryDesc[] local53 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local54 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.SurfaceFluffBuffer>()
		local54[0] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local54[1] = componentType13
		ulong local58 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc7 = SystemUtilities.CreateEntityQueryDesc(local58, local54) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc7 == 0)
            goto INSN_18110B63C
        endif

		if (entityQueryDesc7 == 0)
            goto INSN_18110C147
        endif

		INSN_18110B63C:
		local53[0] = entityQueryDesc7

		[instruction error - managed method being called is null]
		this._OffsetSurfaceFluffQuery = constant161
		Unity.Entities.EntityQueryDesc[] local61 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local62 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.BatchedFluffTransform>()
		local62[0] = componentType14

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.BatchedFluffTiles>()
		local62[1] = componentType15

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local62[2] = componentType16
		ulong local67 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc8 = SystemUtilities.CreateEntityQueryDesc(local67, local62) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc8 == 0)
            goto INSN_18110B727
        endif

		if (entityQueryDesc8 == 0)
            goto INSN_18110C197
        endif

		INSN_18110B727:
		local61[0] = entityQueryDesc8

		[instruction error - managed method being called is null]
		this._OffsetBatchedSurfaceFluffQuery = constant180
		Unity.Entities.EntityQueryDesc[] local70 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local71 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.ChunkFluffSegmentPrefab>()
		local71[0] = componentType17

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local71[1] = componentType18
		ulong local75 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc9 = SystemUtilities.CreateEntityQueryDesc(local75, local71) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc9 == 0)
            goto INSN_18110B7F8
        endif

		if (entityQueryDesc9 == 0)
            goto INSN_18110C1D7
        endif

		INSN_18110B7F8:
		local70[0] = entityQueryDesc9

		[instruction error - managed method being called is null]
		this._OffsetSurfaceFluffSegmentGroupQuery = constant197
		Unity.Entities.EntityQueryDesc[] local78 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local79 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.BatchedFluffSegmentData>()
		local79[0] = componentType19

		Unity.Entities.ComponentType componentType20 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local79[1] = componentType20
		ulong local83 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc10 = SystemUtilities.CreateEntityQueryDesc(local83, local79) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc10 == 0)
            goto INSN_18110B8C9
        endif

		if (entityQueryDesc10 == 0)
            goto INSN_18110C217
        endif

		INSN_18110B8C9:
		local78[0] = entityQueryDesc10

		[instruction error - managed method being called is null]
		this._OffsetBatchedFluffSegmentDataQuery = constant214
		Unity.Entities.EntityQueryDesc[] local86 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local87 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType21 = Unity.Entities.ComponentType.ChunkComponent<Unity.Rendering.ChunkWorldRenderBounds>()
		local87[0] = componentType21

		Unity.Entities.ComponentType componentType22 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local87[1] = componentType22
		ulong local91 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc11 = SystemUtilities.CreateEntityQueryDesc(local91, local87) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc11 == 0)
            goto INSN_18110B99A
        endif

		if (entityQueryDesc11 == 0)
            goto INSN_18110C257
        endif

		INSN_18110B99A:
		local86[0] = entityQueryDesc11

		[instruction error - managed method being called is null]
		this._OffsetChunkWorldRenderBoundsQuery = constant231
		Unity.Entities.EntityQueryDesc[] local94 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local95 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType23 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.SurfaceControlColors>()
		local95[0] = componentType23

		Unity.Entities.ComponentType componentType24 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local95[1] = componentType24
		ulong local99 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc12 = SystemUtilities.CreateEntityQueryDesc(local99, local95) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc12 == 0)
            goto INSN_18110BA68
        endif

		if (entityQueryDesc12 == 0)
            goto INSN_18110C297
        endif

		INSN_18110BA68:
		local94[0] = entityQueryDesc12

		[instruction error - managed method being called is null]
		this._RotateSurfaceControlColorsQuery = constant248
		Unity.Entities.EntityQueryDesc[] local102 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local103 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType25 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.SurfaceControlIndexes>()
		local103[0] = componentType25

		Unity.Entities.ComponentType componentType26 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local103[1] = componentType26
		ulong local107 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc13 = SystemUtilities.CreateEntityQueryDesc(local107, local103) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc13 == 0)
            goto INSN_18110BB39
        endif

		if (entityQueryDesc13 == 0)
            goto INSN_18110C2D7
        endif

		INSN_18110BB39:
		local102[0] = entityQueryDesc13

		[instruction error - managed method being called is null]
		this._RotateSurfaceControlIndexesQuery = constant265
		Unity.Entities.EntityQueryDesc[] local110 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local111 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType27 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.ChunkBaseTerrainHeights>()
		local111[0] = componentType27

		Unity.Entities.ComponentType componentType28 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local111[1] = componentType28
		ulong local115 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc14 = SystemUtilities.CreateEntityQueryDesc(local115, local111) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc14 == 0)
            goto INSN_18110BC0A
        endif

		if (entityQueryDesc14 == 0)
            goto INSN_18110C317
        endif

		INSN_18110BC0A:
		local110[0] = entityQueryDesc14

		[instruction error - managed method being called is null]
		this._RotateBaseTerrainHeightsQuery = constant282
		Unity.Entities.EntityQueryDesc[] local118 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local119 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType29 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.ChunkBaseGameplayHeights>()
		local119[0] = componentType29

		Unity.Entities.ComponentType componentType30 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local119[1] = componentType30
		ulong local123 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc15 = SystemUtilities.CreateEntityQueryDesc(local123, local119) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc15 == 0)
            goto INSN_18110BCDB
        endif

		if (entityQueryDesc15 == 0)
            goto INSN_18110C357
        endif

		INSN_18110BCDB:
		local118[0] = entityQueryDesc15

		[instruction error - managed method being called is null]
		this._RotateBaseGameplayHeightsQuery = constant299
		Unity.Entities.EntityQueryDesc[] local126 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local127 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType31 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.ControllableAreaIdBuffer>()
		local127[0] = componentType31

		Unity.Entities.ComponentType componentType32 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local127[1] = componentType32
		ulong local131 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc16 = SystemUtilities.CreateEntityQueryDesc(local131, local127) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc16 == 0)
            goto INSN_18110BDAC
        endif

		if (entityQueryDesc16 == 0)
            goto INSN_18110C397
        endif

		INSN_18110BDAC:
		local126[0] = entityQueryDesc16

		[instruction error - managed method being called is null]
		this._RotateControllableAreasQuery = constant316
		Unity.Entities.EntityQueryDesc[] local134 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local135 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType33 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MakeStaticOnLoad>()
		local135[0] = componentType33

		Unity.Entities.ComponentType componentType34 = Unity.Entities.ComponentType.Exclude<Unity.Transforms.Static>()
		local135[1] = componentType34
		ulong local139 = 0

		Unity.Entities.EntityQueryDesc entityQueryDesc17 = SystemUtilities.CreateEntityQueryDesc(local139, local135) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc17 == 0)
            goto INSN_18110BE7D
        endif

		if (entityQueryDesc17 == 0)
            goto INSN_18110C3D7
        endif

		INSN_18110BE7D:
		local134[0] = entityQueryDesc17

		[instruction error - managed method being called is null]
		this._MakeStaticQuery = constant333
		Unity.Entities.EntityQueryDesc[] local142 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc18 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc18..ctor()
		Unity.Entities.ComponentType[] local145 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType35 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticTransformIndex>()
		local145[0] = componentType35
		entityQueryDesc18.All = local145
		entityQueryDesc18.Options = 27

		if (componentType35 == 0)
            goto INSN_18110C407
        endif
		local142[0] = entityQueryDesc18

		[instruction error - managed method being called is null]
		this._StaticTransformIndexQuery = constant349

		base.RequireSingletonForUpdate<ProjectM.Terrain.ProcessChunkTask>()
		return
		throw new System.NullReferenceException()

		INSN_18110BFC7:

		INSN_18110BFF7:

		INSN_18110C027:

		INSN_18110C067:

		INSN_18110C0A7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void OnUpdate()
		ulong local2 = 0

		ProjectM.Terrain.ProcessChunkTask singleton = .GetSingleton<ProjectM.Terrain.ProcessChunkTask>()
		  = singleton.
		  = singleton.
		  = singleton.
		Unity.Mathematics.int2 int2 = singleton.ChunkWorldBounds.Max

		Unity.Entities.World world = base.World

		ProjectM.Terrain.EndProcessAfterLoadBarrier existingSystem = world.GetExistingSystem<ProjectM.Terrain.EndProcessAfterLoadBarrier>()
		System.Int32 3 = 3

		world..ctor(3) //(Allocator allocator)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Static' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local20 = 0

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		typeFromHandle.AddComponent(local20, componentType) //(EntityQuery entityQuery, ComponentType componentType)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SkipMergeDirtyWorldBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local26[0] = componentType2

		Unity.Entities.Entity entity = typeFromHandle2.CreateEntity(local26) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean = this.AddComponentData<ProjectM.CustomDirtyTileBoundsEvent>()

		this.OffsetFluffWithSyncPoint()
		ulong local38 = 0

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.ParentTerrain> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.ParentTerrain>()

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetParentTerrainJob>()

		.Add()
		ulong local47 = 0

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainChunk> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Terrain.TerrainChunk>()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetTerrainChunkJob>()

		.Add()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.ChunkSceneId> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Terrain.ChunkSceneId>()

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetChunkSceneIdJob>()

		.Add()
		ulong local66 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.StaticTransformElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.StaticTransformElement>()
		  = bufferFromEntity.

		Unity.Jobs.JobHandle dependency4 = .Dependency

		Unity.Jobs.JobHandle jobHandle4 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetStaticNetworkedLookupJob>()

		.Add()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticTransformIndex> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.StaticTransformIndex>()

		Unity.Jobs.JobHandle dependency5 = .Dependency

		Unity.Jobs.JobHandle jobHandle5 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetStaticTransformIndexJob>()

		.Add()

		this.OffsetStandardTranslationComponents()

		this.RotateChunkBuffers()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		Unity.Jobs.JobHandle jobHandle6 = Unity.Jobs.JobHandle.CombineDependencies()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency6 = .Dependency

		existingSystem.AddJobHandleForProducer()

		existingSystem.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void CreateDirtyEvents(ProjectM.Terrain.ProcessChunkTask& moveChunkTask)
		ProjectM.BoundsMinMax chunkWorldBounds = moveChunkTask.ChunkWorldBounds
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SkipMergeDirtyWorldBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local7) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = .AddComponentData<ProjectM.CustomDirtyTileBoundsEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void SetParentTerrain(ProjectM.Terrain.ProcessChunkTask& moveChunkTask, Unity.Collections.NativeList`1<Unity.Jobs.JobHandle> allInputDeps)
		ulong local3 = 0

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.ParentTerrain> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.ParentTerrain>()
		Unity.Entities.EntityQuery _ParentTerrainQuery = this._ParentTerrainQuery
		Unity.Entities.Entity terrainEntity = moveChunkTask.TerrainEntity

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetParentTerrainJob>()

		allInputDeps.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void SetTerrainChunk(ProjectM.Terrain.ProcessChunkTask moveChunkTask, Unity.Collections.NativeList`1<Unity.Jobs.JobHandle> allInputDeps)
		ulong local3 = 0

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainChunk> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.TerrainChunk>()
		  = moveChunkTask.
		ProjectM.Terrain.ChunkSceneType sceneType = moveChunkTask.ChunkId.SceneType
		Unity.Entities.EntityQuery _TerrainChunkQuery = this._TerrainChunkQuery
		  = moveChunkTask.
		  = moveChunkTask.

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetTerrainChunkJob>()

		allInputDeps.Add()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.ChunkSceneId> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Terrain.ChunkSceneId>()
		  = moveChunkTask.
		  = moveChunkTask.
		  = moveChunkTask.
		Unity.Entities.EntityQuery _ChunkSceneIdQuery = this._ChunkSceneIdQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetChunkSceneIdJob>()

		allInputDeps.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void OffsetStandardTranslationComponents(ProjectM.Terrain.ProcessChunkTask& moveChunkTask, Unity.Collections.NativeList`1<Unity.Jobs.JobHandle> allInputDeps)
		ulong local3 = 0

		Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.WorldRenderBounds> componentTypeHandle = .GetComponentTypeHandle<Unity.Rendering.WorldRenderBounds>()
		  = moveChunkTask.
		  = moveChunkTask.
		  = moveChunkTask.
		Unity.Entities.EntityQuery _OffsetWorldRenderBoundsQuery = this._OffsetWorldRenderBoundsQuery

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetWorldRenderBoundsJob>()

		allInputDeps.Add()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> componentTypeHandle2 = .GetComponentTypeHandle<Unity.Transforms.LocalToWorld>()
		  = moveChunkTask.
		  = moveChunkTask.
		  = moveChunkTask.
		Unity.Entities.EntityQuery _OffsetLocalToWorldQuery = this._OffsetLocalToWorldQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetLocalToWorldJob>()

		allInputDeps.Add()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle3 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation> componentTypeHandle4 = .GetComponentTypeHandle<Unity.Transforms.Rotation>()
		  = moveChunkTask.
		  = moveChunkTask.
		  = moveChunkTask.
		Unity.Entities.EntityQuery _OffsetTranslationQuery = this._OffsetTranslationQuery

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetTranslationJob>()

		allInputDeps.Add()
		  = moveChunkTask.
		  = moveChunkTask.
		  = moveChunkTask.

		Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.ChunkWorldRenderBounds> componentTypeHandle5 = .GetComponentTypeHandle<Unity.Rendering.ChunkWorldRenderBounds>()
		Unity.Entities.EntityQuery _OffsetChunkWorldRenderBoundsQuery = this._OffsetChunkWorldRenderBoundsQuery

		Unity.Jobs.JobHandle dependency4 = .Dependency

		Unity.Jobs.JobHandle jobHandle4 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetChunkWorldRenderBoundsJob>()

		allInputDeps.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void OffsetStaticNetworkedLookup(ProjectM.Terrain.ProcessChunkTask& moveChunkTask, Unity.Collections.NativeList`1<Unity.Jobs.JobHandle> allInputDeps)
		ulong local3 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.StaticTransformElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.StaticTransformElement>()
		  = moveChunkTask.
		  = bufferFromEntity.
		  = moveChunkTask.
		  = moveChunkTask.

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetStaticNetworkedLookupJob>()

		allInputDeps.Add()
		ProjectM.Terrain.TerrainChunk terrainChunk = moveChunkTask.TerrainChunk

		Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticTransformIndex> componentTypeHandle = .GetComponentTypeHandle<ProjectM.StaticTransformIndex>()
		Unity.Entities.EntityQuery _StaticTransformIndexQuery = this._StaticTransformIndexQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetStaticTransformIndexJob>()

		allInputDeps.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void OffsetFluffWithSyncPoint(ProjectM.Terrain.ProcessChunkTask& moveChunkTask, Unity.Collections.NativeList`1<Unity.Jobs.JobHandle> allInputDeps)
		ProjectM.Terrain.OrthogonalRotation chunkRotation = moveChunkTask.ChunkRotation
		ulong local4 = 0

		ProjectM.Tiles.TileRotation tileRotation = ProjectM.Terrain.OrthogonalRotationExtension.ToTileRotation(chunkRotation) //(OrthogonalRotation rotation)
		ProjectM.Terrain.TerrainChunk terrainChunk = moveChunkTask.TerrainChunk

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.ChunkFluffSegmentPrefab> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.ChunkFluffSegmentPrefab>()
		Unity.Entities.EntityQuery _OffsetSurfaceFluffSegmentGroupQuery = this._OffsetSurfaceFluffSegmentGroupQuery

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetSurfaceFluffSegmentGroup>()

		allInputDeps.Add()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Terrain.BatchedFluffSegmentData>()
		Unity.Entities.EntityQuery _OffsetBatchedFluffSegmentDataQuery = this._OffsetBatchedFluffSegmentDataQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetBatchedFluffSegmentData>()

		allInputDeps.Add()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.SurfaceFluffBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Terrain.SurfaceFluffBuffer>()
		  = moveChunkTask.
		  = moveChunkTask.
		  = moveChunkTask.
		Unity.Entities.EntityQuery _OffsetSurfaceFluffQuery = this._OffsetSurfaceFluffQuery

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetSurfaceFluffJob>()

		allInputDeps.Add()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTransform> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Terrain.BatchedFluffTransform>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTiles> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.Terrain.BatchedFluffTiles>()
		ProjectM.Terrain.OrthogonalRotation chunkRotation2 = moveChunkTask.ChunkRotation
		  = moveChunkTask.
		  = moveChunkTask.
		  = moveChunkTask.

		ProjectM.Tiles.TileRotation tileRotation2 = ProjectM.Terrain.OrthogonalRotationExtension.ToTileRotation(chunkRotation2) //(OrthogonalRotation rotation)
		Unity.Entities.EntityQuery _OffsetBatchedSurfaceFluffQuery = this._OffsetBatchedSurfaceFluffQuery

		Unity.Jobs.JobHandle dependency4 = .Dependency

		Unity.Jobs.JobHandle jobHandle4 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetBatchedSurfaceFluffJob>()

		allInputDeps.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	static Unity.Mathematics.int2 RotateLocalChunkTile(Unity.Mathematics.int2 chunkTile, ProjectM.Tiles.TileRotation tileRotation, System.Boolean rotateAroundTileCenter)

		ProjectM.Tiles.TileUtility.RotateTilePosition()
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	static ProjectM.BoundsMinMax RotateLocalChunkBounds(ProjectM.BoundsMinMax bounds, ProjectM.Tiles.TileRotation tileRotation)

		ProjectM.Tiles.TileUtility.RotateTilePosition()
		 += 160

		ProjectM.Tiles.TileUtility.RotateTilePosition()
		 += 160
		System.Byte local6 = tileRotation.value__
		if (tileRotation >= bounds) Unity.Mathematics.int2 local7 = bounds.Min
		if (tileRotation <= bounds) Unity.Mathematics.int2 local8 = bounds.Min
		ulong local9 = 0
		bounds.Min = local9
		bounds.Max = local9

		bounds..ctor()
		return bounds



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void RotateChunkBuffers(ProjectM.Terrain.ProcessChunkTask& moveChunkTask, Unity.Collections.NativeList`1<Unity.Jobs.JobHandle> allInputDeps)

		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.SurfaceControlColors> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Terrain.SurfaceControlColors>()

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_SurfaceControlColors>()

		allInputDeps.Add()

		Unity.Entities.BufferTypeHandle`1<Unity.Jobs.JobHandle> bufferTypeHandle2 = allInputDeps.GetBufferTypeHandle<ProjectM.Terrain.SurfaceControlIndexes>()

		Unity.Jobs.JobHandle dependency2 = allInputDeps.Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_SurfaceControlIndexes>()

		allInputDeps.Add()

		Unity.Entities.BufferTypeHandle`1<Unity.Jobs.JobHandle> bufferTypeHandle3 = allInputDeps.GetBufferTypeHandle<ProjectM.Terrain.ChunkBaseTerrainHeights>()

		Unity.Jobs.JobHandle dependency3 = allInputDeps.Dependency

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_ChunkBaseTerrainHeights>()

		allInputDeps.Add()

		Unity.Entities.BufferTypeHandle`1<Unity.Jobs.JobHandle> bufferTypeHandle4 = allInputDeps.GetBufferTypeHandle<ProjectM.Terrain.ChunkBaseGameplayHeights>()

		Unity.Jobs.JobHandle dependency4 = allInputDeps.Dependency

		Unity.Jobs.JobHandle jobHandle4 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_ChunkBaseGameplayHeights>()

		allInputDeps.Add()

		Unity.Entities.BufferTypeHandle`1<Unity.Jobs.JobHandle> bufferTypeHandle5 = allInputDeps.GetBufferTypeHandle<ProjectM.Terrain.ControllableAreaIdBuffer>()

		Unity.Jobs.JobHandle dependency5 = allInputDeps.Dependency

		Unity.Jobs.JobHandle jobHandle5 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_ControllableAreas>()

		allInputDeps.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.ProcessChunkTask>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ProcessChunkTask_1 = constant12
		return
		throw new System.NullReferenceException()


