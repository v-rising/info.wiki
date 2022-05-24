Type: TagStaticCollidersSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.LoadToTargetWorld>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 112 = 112
		ulong local4 = 0
		System.Int32 80 = 80

		ProjectM.LoadToTargetWorld singleton = .GetSingleton<ProjectM.LoadToTargetWorld>()

		if (singleton == 2)
		    ulong local7 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Parent> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Parent>()
		    Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.StaticTileModel> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Tiles.StaticTileModel>()
		    Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 112 = 112

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local23 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		    System.Int64 local29 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant41 != 0)
                goto INSN_180FA25BD
            endif

		    if (local29 == 0)
                goto INSN_180FA23AD
            endif
		    System.UInt32 local31 = local29 - 1

		    INSN_180FA23AD:

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager
		    System.Int64 local39 = 1
		    Unity.Entities.EntityQueryDesc[] local40 = new Unity.Entities.EntityQueryDesc[1]
		    System.Int64 local41 = 2
		    Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[2]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		    local42[0] = componentType

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		    local42[1] = componentType2
		    System.Int32 27 = 27

		    Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local42) //(EntityQueryOptions options, ComponentType[] componentTypes)

		    if (entityQueryDesc == 0)
                goto INSN_180FA24A2
            endif

		    if (entityQueryDesc == 0)
                goto INSN_180FA25E8
            endif

		    INSN_180FA24A2:
		    local40[0] = entityQueryDesc

		    [instruction error - managed method being called is null]

		    .AddComponent<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()

		    [instruction error - managed method being called is null]
		    ulong local50 = 0

		    [instruction error - managed method being called is null]

		    .CompleteDependency()
		    ulong local53 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_180FA254B
            endif
		     += 8

		    INSN_180FA254B:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1>(local50, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local50) //(IntPtr markerPtr)

		    if (constant76 != 0)
                goto INSN_180FA2608
            endif
		endif
        
		return

		INSN_180FA25BD:

		INSN_180FA25E8:

		INSN_180FA2608:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	static System.Boolean CheckIfStaticHierarchy(Unity.Entities.Entity entity, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Parent> getParent, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.StaticTileModel> getStaticTileModel)

		System.Boolean boolean = getStaticTileModel.HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = getParent.HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
		        return boolean2
		    endif
            

		    Unity.Transforms.Parent item = getParent.Item
		    Unity.Entities.LookupCache m_Cache = getStaticTileModel.m_Cache
		    Unity.Entities.LookupCache m_Cache2 = getParent.m_Cache

		    System.Boolean boolean3 = ProjectM.Shared.Systems.TagStaticCollidersSystem.CheckIfStaticHierarchy()
		    return boolean3
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		local7[0] = componentType
		entityQueryDesc.All = local7
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant41' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		local24[0] = componentType2
		entityQueryDesc2.All = local24
		entityQueryDesc2.Options = 27

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant60
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant70 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant70' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local36 = 1
		Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LoadToTargetWorld>()
		local37[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadToTargetWorld_7 = constant79
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001D4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.TagStaticCollidersSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000001DB$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


