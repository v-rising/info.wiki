Type: CritterSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._LocalPlayerQuery = constant24

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant25
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem existingSystem = world2.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world3.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 96 = 96
		ulong local4 = 0
		System.Int64 local5 = 328
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 256
		ulong local9 = 0
		ulong local10 = 0
		System.Int64 local11 = 456
		ulong local12 = 0

		Unity.Core.TimeData local13 = base.Time
		System.Single local14 = local13.DeltaTime
		ulong local15 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local16 = base.Entities
		ulong local17 = 0
		ulong local18 = 0

		.ScheduleTimeInitialize()
		ulong local19 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local20 = this.<>UpdateCrittersHybrid_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local21 = ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local22 = 0
		Unity.Profiling.ProfilerMarker local23 = this.<>UpdateCrittersHybrid_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid>(local17, local20, local21) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local25 = 1
		System.Int64 local26 = 1
		ulong local27 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local17) //(IntPtr markerPtr)

		if (constant29 == 0)

		    if (local25 != 0)
		        System.UInt32 local28 = local25 - 1
		    endif
            
		    ulong local29 = 0

		    [instruction error - managed method being called is null]
		    ulong local30 = 0

		    Unity.Entities.Entity local31 = .GetLocalUser()
		    ulong local32 = 0

		    [instruction error - managed method being called is null]
		    ulong local33 = 0

		    [instruction error - managed method being called is null]

		    if (local31 != 0)
                goto INSN_182ADF057
            endif
		    ulong local34 = 0

		    Unity.Entities.EntityManager local35 = .EntityManager

		    Unity.Transforms.Translation local36 = .GetComponentData<Unity.Transforms.Translation>()
		      = local36.
		    ulong local37 = 0

		    Unity.Entities.EntityManager local38 = .EntityManager

		    ProjectM.EntityInput local39 = .GetComponentData<ProjectM.EntityInput>()
		    System.Single local40 = local39.AimPosition.z
		    Unity.Mathematics.float3 local41 = local39.AimDirection
		    Unity.Mathematics.float3 local42 = local39.AimPositionPlane
		    System.Int32 local43 = local39.HoveredEntity.Version
		    ProjectM.InputState local44 = local39.State
		    ProjectM.InputFlag local45 = local39.State.InputsDown
		    ProjectM.InputFlag local46 = local39.State.InputsUpInThisContext
		    ulong local48 = 0

		    if (local47 > local48)
                goto INSN_182ADEA20
            endif
		    System.Single local49 = local39.AimPosition.z
		    Unity.Mathematics.float3 local50 = local39.AimDirection
		    Unity.Mathematics.float3 local51 = local39.AimPositionPlane
		    System.Int32 local52 = local39.HoveredEntity.Version
		    ProjectM.InputState local53 = local39.State
		    ProjectM.InputFlag local54 = local39.State.InputsDown
		    ProjectM.InputFlag local55 = local39.State.InputsUpInThisContext
		    System.Single local56 = local39.AimPosition.z
		    Unity.Mathematics.float3 local57 = local39.AimDirection
		    Unity.Mathematics.float3 local58 = local39.AimPositionPlane
		    System.Int32 local59 = local39.HoveredEntity.Version
		    ProjectM.InputState local60 = local39.State
		    ulong local62 = 0

		    INSN_182ADEA20:
		    ulong local63 = 0

		    [instruction error - managed method being called is null]
		    ulong local64 = 0
		    System.Int32 96 = 96
		    ulong local65 = 0

		    .ScheduleTimeInitialize()
		    ulong local66 = 0

		    .CompleteDependency()
		    ulong local67 = 0

		    System.Boolean local68 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (local68 == False)
                goto INSN_182ADEA8E
            endif
		     += 8

		    INSN_182ADEA8E:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local69 = ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS.s_RunWithoutJobSystemDelegateFieldNoBurst
		    ulong local70 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS>()
		    local25 += 1
		    ulong local72 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local61 != 0)
                goto INSN_182ADF08F
            endif

		    if (local25 == 0)
                goto INSN_182ADEB1D
            endif
		    System.UInt32 local73 = local25 - 1

		    INSN_182ADEB1D:
		    ulong local74 = 0

		    .WriteToDisplayClass()
		    ulong local75 = 0

		    Unity.Physics.CollisionWorld local76 = .GetCollisionWorldAndComplete()
		    Unity.Physics.Broadphase local77 = local76.Broadphase
		      = local76.
		      = local76.
		      = local76.
		      = local76.
		      = local76.
		      = local76.
		    Unity.Physics.Broadphase local78 = local76.Broadphase
		      = local76.
		      = local76.
		      = local76.
		      = local76.
		      = local76.
		    ulong local80 = 0
		    ulong local81 = 0

		    [instruction error - managed method being called is null]
		    ulong local82 = 0
		    System.Int64 local83 = 328
		    ulong local84 = 0

		    .ScheduleTimeInitialize()
		    ulong local85 = 0

		    .CompleteDependency()
		    ulong local86 = 0

		    System.Boolean local87 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (local87 == False)
                goto INSN_182ADEC62
            endif
		     += 8

		    INSN_182ADEC62:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local88 = ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles.s_RunWithoutJobSystemDelegateFieldNoBurst
		    ulong local89 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles>()
		    local73 += 1
		    ulong local91 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local61 != 0)
                goto INSN_182ADF09A
            endif

		    if (local73 == 0)
                goto INSN_182ADECF1
            endif
		    System.UInt32 local92 = local73 - 1
		    local73 = local92
		    if ( == 680) local73 = local92

		    INSN_182ADECF1:
		    ulong local93 = 0

		    .WriteToDisplayClass()
		    ulong local94 = 0

		    [instruction error - managed method being called is null]
		    ulong local95 = 0
		    ulong local96 = 0

		    [instruction error - managed method being called is null]
		    ulong local97 = 0

		    .CompleteDependency()
		    ulong local98 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()
		    ulong local99 = 0

		    .Execute()
		    local73 += 1
		    ulong local101 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local95) //(IntPtr markerPtr)

		    if (local61 != 0)
                goto INSN_182ADF0A5
            endif

		    if (local73 == 0)
                goto INSN_182ADEDE1
            endif
		    System.UInt32 local102 = local73 - 1
		    local73 = local102
		    if ( == 805) local73 = local102

		    INSN_182ADEDE1:
		    ulong local103 = 0

		    [instruction error - managed method being called is null]
		    ulong local104 = 0

		    ProjectM.Terrain.TerrainChunkLookup local105 = .GetChunksAndComplete()
		    System.Int64 local106 = 1

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local107 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		      = local107.
		    System.Int64 local108 = 1

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local109 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		      = local109.

		    ProjectM.Tiles.TileMapCollisionMath/MapData local121 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local122 = local121._GetTileCollision
		      = local121.



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	Unity.Entities.Entity GetLocalUser()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		throw new System.MissingMethodException()

		if (constant11 == 0)

		    if (local8 == 56)
		        return local7
		    endif
            
		    ulong local10 = 0

		    [instruction error - managed method being called is null]
		    return local9
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<HybridCritterComponent>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModel>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>UpdateCrittersHybrid_entityQuery = constant39
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateCrittersHybrid", {'constant45' (constant value of type System.UInt16)}, local14, local16) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateCrittersHybrid_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.Hybrid.CritterSystem.<>GetEntityQuery_ForUpdateCrittersDOTS_From()
		this.<>UpdateCrittersDOTS_entityQuery = constant47
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local22 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local22, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		System.Int32 constant57 = 1
		ulong local26 = 0
		ulong local27 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateCrittersDOTS", {'constant57' (constant value of type System.UInt16)}, local26, local27) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateCrittersDOTS_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Hybrid.CritterSystem.<>GetEntityQuery_ForFlyingCritter_AvoidObstacles_From()
		this.<>FlyingCritter_AvoidObstacles_entityQuery = constant59
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local33 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local33, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		System.Int32 constant69 = 1
		ulong local37 = 0
		ulong local38 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FlyingCritter_AvoidObstacles", {'constant69' (constant value of type System.UInt16)}, local37, local38) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FlyingCritter_AvoidObstacles_profilerMarker = intPtr3
		System.Int64 local40 = 1
		Unity.Entities.EntityQueryDesc[] local41 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local41[0] = entityQueryDesc2
		System.Int64 local44 = 1
		Unity.Entities.ComponentType[] local45 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CritterData>()
		local45[0] = componentType3
		entityQueryDesc2.All = local45

		[instruction error - managed method being called is null]
		ulong local48 = 0
		ulong local49 = 0
		System.Int32 constant86 = 1
		this.<>SpawnCritterSequences_entityQuery = constant85

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnCritterSequences", {'constant86' (constant value of type System.UInt16)}, local48, local49) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnCritterSequences_profilerMarker = intPtr4

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.Hybrid.CritterSystem.<>GetEntityQuery_ForGroundCritter_AvoidObstacles_From()
		this.<>GroundCritter_AvoidObstacles_entityQuery = constant89
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local55 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local55, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local59 = 0
		ulong local60 = 0
		System.Int32 constant99 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GroundCritter_AvoidObstacles", {'constant99' (constant value of type System.UInt16)}, local59, local60) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GroundCritter_AvoidObstacles_profilerMarker = intPtr5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCrittersHybrid_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<HybridCritterComponent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModel>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCrittersDOTS_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFlyingCritter_AvoidObstacles_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnCritterSequences_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CritterData>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGroundCritter_AvoidObstacles_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CritterData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateCrittersDOTS_RunWithoutJobSystem_000025B6$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	static System.Void Initialize$<>c__DisplayClass_FlyingCritter_AvoidObstacles_RunWithoutJobSystem_000025BF$BurstDirectCall()

		if (constant1 == 0)
		endif
        
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem
	static System.Void Initialize$<>c__DisplayClass_GroundCritter_AvoidObstacles_RunWithoutJobSystem_000025D1$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


