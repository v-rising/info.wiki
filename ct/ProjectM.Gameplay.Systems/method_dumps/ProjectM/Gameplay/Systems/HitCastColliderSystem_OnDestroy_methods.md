Type: HitCastColliderSystem_OnDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem2

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'HitTriggerEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local10[0] = componentType

		Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(local10) //(ComponentType[] types)
		this._HitTriggerEventArchetype = entityArchetype
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()

		System.Boolean boolean = base.HasSingleton<ProjectM.Physics.DebugShowPhysicsCasts>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Immaterial>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Physics.PhysicsParent>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellBlockWhileImmaterial> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.SpellBlockWhileImmaterial>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		ulong local27 = 0
		System.Int32 20 = 20
		System.Int32 3 = 3

		..ctor(20, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local28 = 0
		System.Int32 20 = 20
		System.Int32 3 = 3

		..ctor(20, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local29 = 0
		System.Int32 20 = 20
		System.Int32 3 = 3

		..ctor(20, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local30 = 0
		System.Int32 20 = 20
		System.Int32 3 = 3

		..ctor(20, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local31 = 0
		System.Int32 8 = 8
		System.Int32 3 = 3

		..ctor(8, 3) //(Int32 initialCapacity, Allocator allocator)

		Unity.Core.TimeData time = base.Time

		ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs getHitColliderComponentsFuncs = ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs.Create()
		System.Int32 3 = 3
		  = getHitColliderComponentsFuncs.

		if (_TerrainManager == 0)
		    ulong local42 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local50 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_1828D0E32
            endif
		     += 8

		    INSN_1828D0E32:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		    ulong local55 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant76 != 0)
                goto INSN_1828D103D
            endif

		    [instruction error - managed method being called is null]

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1828D0FA3
            endif

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Int32 length2 = .Length

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .CreateEntity()

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_1828D0FA3
            endif

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.Gameplay.Systems.HitTriggerEvent item = .Item

		    .SetComponentData<ProjectM.Gameplay.Systems.HitTriggerEvent>()
		    local55 += 1

		    System.Int32 length4 = .Length

		    INSN_1828D0FA3:

		    .Dispose()

		    .Dispose()

		    .Dispose()

		    .Dispose()

		    .Dispose()

		    .Dispose()
		    return
		    throw new System.NullReferenceException()

		    INSN_1828D103D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HitColliderCast/CollisionCastOnDestroy>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.HitTrigger>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HitColliderCast>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitCastColliderSystem_OnDestroy
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000149B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


