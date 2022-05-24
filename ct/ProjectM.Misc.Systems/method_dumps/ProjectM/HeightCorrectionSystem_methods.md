Type: HeightCorrectionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant13

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world3 = base.World

		ProjectM.CurveCollectionSystem orCreateSystem2 = world3.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollection = orCreateSystem2

		System.UInt16 uInt16 = ProjectM.Terrain.HeightOptimization.Compress(-50) //(Single height)
		this._DefaultHeight = uInt16
		ulong local15 = 0

		..ctor()
		this._TileHeights = local15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 80 = 80
		System.Int32 120 = 120
		System.Int32 80 = 80
		System.Int32 104 = 104
		ulong local8 = 0
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		Unity.Physics.CollisionWorld collisionWorldAsync = _CollisionSystem.GetCollisionWorldAsync(local1) //(JobHandle& collisionWorldDeps)
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		ProjectM.CurveCollectionSystem _CurveCollection = this._CurveCollection

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ulong local25 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = bufferFromEntity.
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()
		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkGameplayHeights> _TileHeights = this._TileHeights
		ProjectM.Terrain.ChunkGameplayHeights _DefaultHeight = this._DefaultHeight

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 120 = 120

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>WriteHeightTile_entityQuery = this.<>WriteHeightTile_entityQuery
		ulong local42 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>WriteHeightTile_profilerMarker = this.<>WriteHeightTile_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant52 != 0)
            goto INSN_182A77C1A
        endif

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency2 = .Dependency
		System.Int32 80 = 80

		.ScheduleTimeInitialize()

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_SnapToHeight>()

		.set_Dependency()

		Unity.Core.TimeData time = .Time
		System.Single deltaTime = time.DeltaTime

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency3 = .Dependency
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FallToHeight>()

		.set_Dependency()

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency4 = .Dependency

		.ScheduleTimeInitialize()

		if (constant52 != 0)
            goto INSN_182A77B00
        endif

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_FlyToHeight>()

		.set_Dependency()

		Unity.Jobs.JobHandle dependency5 = .Dependency

		.AddCollisionWorldDependency()
		return
		throw new System.NullReferenceException()

		INSN_182A77C1A:



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Height>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>WriteHeightTile_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.HeightCorrectionSystem/ProjectM.<>c__DisplayClass_WriteHeightTile.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("WriteHeightTile", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>WriteHeightTile_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 3
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SnapToHeight>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local25[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Height>()
		local25[2] = componentType5
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>SnapToHeight_entityQuery = constant65

		Unity.Entities.EntityQuery entityQuery = ProjectM.HeightCorrectionSystem.<>GetEntityQuery_ForFallToHeight_From()
		this.<>FallToHeight_entityQuery = constant67

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.HeightCorrectionSystem.<>GetEntityQuery_ForFlyToHeight_From()
		this.<>FlyToHeight_entityQuery = constant71
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForWriteHeightTile_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Height>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSnapToHeight_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SnapToHeight>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Height>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFallToHeight_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FallToHeight>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Height>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CanFly>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFlyToHeight_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FallToHeight>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CanFly>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Height>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionSystem
	static System.Void Initialize$<>c__DisplayClass_WriteHeightTile_RunWithoutJobSystem_0000004D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


