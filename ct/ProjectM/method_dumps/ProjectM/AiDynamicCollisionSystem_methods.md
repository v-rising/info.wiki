Type: AiDynamicCollisionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionDetectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionDetectionSystem>()
		this._CollisionDetectionSystem = orCreateSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem
	System.Void OnUpdate()
		ulong local5 = 0
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()
		System.Boolean everyoneIsAdmin = smart.EveryoneIsAdmin
		System.Boolean _Initialized = smart._Initialized

		if (_Initialized == False)

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.DynamicCollision>()
		    Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CollisionRadius> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CollisionRadius>()
		    Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		    Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		    ProjectM.CollisionDetectionSystem _CollisionDetectionSystem = this._CollisionDetectionSystem

		    ProjectM.CollisionDetection collisionDetectionAndComplete = .GetCollisionDetectionAndComplete()

		    Unity.Core.TimeData time = base.Time
		    System.Single deltaTime = time.DeltaTime
		    ulong local31 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local39 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant42 != 0)
                goto INSN_1822F5C50
            endif

		    .WriteToDisplayClass()

		    .Dispose()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1822F5C50:



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AiDynamicCollisionSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiDynamicCollisionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LastTranslation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CollisionRadius>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkInterpolated_Shared>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DynamicCollision>()
		local4[4] = componentType5
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local10[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PlayerCharacter>()
		local10[1] = componentType7
		entityQueryDesc.None = local10

		[instruction error - managed method being called is null]
		componentSystem. = constant47
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiDynamicCollisionSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000014A7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


