Type: EntityControlSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'User' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant21

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		this._IsServer = isServerWorld

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ClientReplayPlayerEnabledSingleton = constant25
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 88 = 88
		System.Boolean _IsServer = this._IsServer

		if (_IsServer == False)

		    System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		    if (boolean == False)
                goto INSN_182500E53
            endif

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		endif
        

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter != False)
            goto INSN_182500D35
        endif

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		Unity.Collections.NativeArray`1<ProjectM.Network.User> nativeArray2 = .ToComponentDataArray<ProjectM.Network.User>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray3 = .ToEntityArray()

		if (nativeArray3 <= 0)
            goto INSN_182500CFC
        endif

		if (_IsServer == False)
            goto INSN_182500712
        endif

		INSN_182500712:

		[instruction error - managed method being called is null]

		if (local19 == 0)
            goto INSN_1825007DC
        endif

		System.Boolean boolean2 = .TryGetSyncedEntity(local5) //(Entity& entity)

		if (boolean2 == False)
            goto INSN_1825007DC
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean3 = .Exists(local5) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1825007DC
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.Network.LocalCharacter>(local5) //(Entity entity)

		if (boolean4 != False)
            goto INSN_1825007DC
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()

		System.Boolean boolean5 = .AddComponent(local5, componentType) //(Entity entity, ComponentType componentType)

		INSN_1825007DC:

		System.Boolean boolean6 = .TryGetSyncedEntity(local5) //(Entity& entity)

		if (boolean6 == False)
            goto INSN_182500CB5
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean7 = .HasComponent<Unity.Entities.SpawnTag>(local5) //(Entity entity)

		if (boolean7 != False)
            goto INSN_182500CB5
        endif

		[instruction error - managed method being called is null]

		if (boolean7 == False)
            goto INSN_182500AEE
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.ControlledBy>()

		if (boolean8 == False)
            goto INSN_1825008A0
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean9 = .RemoveComponent<ProjectM.ControlledBy>()

		INSN_1825008A0:

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		System.Boolean boolean10 = .HasComponent<ProjectM.Network.IsConnected>()

		if (boolean10 == False)
            goto INSN_1825008FA
        endif

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean11 = .RemoveComponent<ProjectM.Network.IsConnected>()

		INSN_1825008FA:

		if (local19 == 0)
            goto INSN_182500959
        endif

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		System.Boolean boolean12 = .HasComponent<ProjectM.Network.LocalControlled>()

		if (boolean12 == False)
            goto INSN_182500959
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean13 = .RemoveComponent<ProjectM.Network.LocalControlled>()

		INSN_182500959:

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		System.Boolean boolean14 = EntityManagerExtensions.TryGetComponentData<ProjectM.InventoryOwner>()

		if (boolean14 == False)
            goto INSN_182500A2D
        endif

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		System.Boolean boolean15 = EntityManagerExtensions.TryGetBuffer<ProjectM.Network.OnlySyncToUserBuffer>()

		if (boolean15 == False)
            goto INSN_182500A2D
        endif

		Unity.Entities.DynamicBuffer`1<Unity.Entities.Entity> dynamicBuffer = .Reinterpret<Unity.Entities.Entity>()

		Unity.Collections.NativeArray`1<T> nativeArray4 = .AsNativeArray()

		System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>()

		.RemoveAtSwapBack(int32) //(Int32 index)

		INSN_182500A2D:

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		System.Boolean boolean16 = EntityManagerExtensions.TryGetComponentData<ProjectM.InventoryOwner>(entityManager13, local5, local6) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean16 == False)
            goto INSN_182500A9B
        endif

		Unity.Entities.EntityManager entityManager14 = base.EntityManager

		System.Boolean boolean17 = EntityManagerExtensions.TryGetBuffer<ProjectM.Network.OnlySyncToUserBuffer>()

		if (boolean17 == False)
            goto INSN_182500A9B
        endif

		System.Int32 int322 = .Add()

		INSN_182500A9B:

		Unity.Entities.EntityManager entityManager15 = base.EntityManager

		.SetComponentData<ProjectM.Controller>()

		INSN_182500AEE:

		Unity.Entities.EntityManager entityManager16 = base.EntityManager

		System.Boolean boolean18 = .Exists(local5) //(Entity entity)

		if (boolean18 == False)
            goto INSN_182500CB5
        endif

		if (boolean7 == False)
            goto INSN_182500BEF
        endif

		if (local19 == 0)
            goto INSN_182500B92
        endif

		Unity.Entities.EntityManager entityManager17 = base.EntityManager

		System.Boolean boolean19 = .HasComponent<ProjectM.Network.LocalControlled>(local5) //(Entity entity)

		if (boolean19 != False)
            goto INSN_182500B92
        endif

		Unity.Entities.EntityManager entityManager18 = base.EntityManager

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()

		System.Boolean boolean20 = .AddComponent(local5, componentType2) //(Entity entity, ComponentType componentType)

		INSN_182500B92:

		Unity.Entities.EntityManager entityManager19 = base.EntityManager

		System.Boolean boolean21 = .HasComponent<ProjectM.ControlledBy>(local5) //(Entity entity)

		if (boolean21 != False)
            goto INSN_182500BEF
        endif

		Unity.Entities.EntityManager entityManager20 = base.EntityManager

		System.Boolean boolean22 = .AddComponentData<ProjectM.ControlledBy>()

		INSN_182500BEF:

		Unity.Entities.EntityManager entityManager21 = base.EntityManager

		System.Boolean boolean23 = .HasComponent<ProjectM.Network.IsConnected>()

		Unity.Entities.EntityManager entityManager22 = base.EntityManager

		System.Boolean boolean24 = .HasComponent<ProjectM.Network.IsConnected>(local5) //(Entity entity)

		if (boolean23 == False)
            goto INSN_182500C7B
        endif

		if (boolean24 != False)
            goto INSN_182500C7B
        endif

		Unity.Entities.EntityManager entityManager23 = base.EntityManager

		System.Boolean boolean25 = .AddComponent<ProjectM.Network.IsConnected>(local5) //(Entity entity)

		INSN_182500C7B:

		if (boolean25 == False)
            goto INSN_182500CB5
        endif

		Unity.Entities.EntityManager entityManager24 = base.EntityManager

		System.Boolean boolean26 = .RemoveComponent<ProjectM.Network.IsConnected>(local5) //(Entity entity)

		INSN_182500CB5:
		local5 += 1
		local5 += 20
		local5 += 8
		local5 += 136

		INSN_182500CFC:
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		INSN_182500D35:

		if (_IsServer != False)
            goto INSN_182500D52
        endif

		System.Boolean boolean27 = .HasSingleton()

		if (boolean27 == False)
            goto INSN_182500E53
        endif

		INSN_182500D52:

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local132 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_182500DE7
        endif
		 += 8

		INSN_182500DE7:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (_IsServer != False)
            goto INSN_182500E6E
        endif

		[instruction error - managed method being called is null]

		INSN_182500E53:
		return

		INSN_182500E6E:



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityInput>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandBufferElement>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant34
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.EntityControlSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant44 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant44' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local22[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_8 = constant52
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityInput>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandBufferElement>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityControlSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000884$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


