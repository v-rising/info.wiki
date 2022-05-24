Type: AbilityRotateTowardAimDuringCastSystem_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollection = orCreateSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[4]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'RotateTowardsAimDirectionDuringCastActive' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local7[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'DestroyState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local7[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'DestroyData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local7[3] = componentType4

		Unity.Entities.Entity entity = .CreateEntity(local7) //(ComponentType[] types)
		this._RotateDuringCastActivePrefab = entity

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTime = constant35
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		ProjectM.CurveCollectionSystem _CurveCollection = this._CurveCollection

		[instruction error - managed method being called is null]

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		endif
        

		Unity.Core.TimeData time = base.Time
		ulong local15 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		Unity.Entities.Entity _RotateDuringCastActivePrefab = this._RotateDuringCastActivePrefab

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>InitializeRotateDuringCast_entityQuery = this.<>InitializeRotateDuringCast_entityQuery
		ulong local25 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_1812240A4
        endif
		 += 8

		INSN_1812240A4:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeRotateDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>InitializeRotateDuringCast_profilerMarker = this.<>InitializeRotateDuringCast_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeRotateDuringCast>()
		System.Int64 local31 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant33 != 0)
            goto INSN_1812242A3
        endif

		if (local31 == 0)
            goto INSN_181224125
        endif
		System.UInt32 local33 = local31 - 1

		INSN_181224125:

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		ulong local39 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local46 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1812241E8
        endif
		 += 8

		INSN_1812241E8:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant53 != 0)
            goto INSN_1812242AE
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_1812242A3:

		INSN_1812242AE:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	static System.Double VectorAngle(Unity.Mathematics.float2 p1, Unity.Mathematics.float2 p2)
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>InitializeRotateDuringCast_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeRotateDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeRotateDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeRotateDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("InitializeRotateDuringCast", {'constant39' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>InitializeRotateDuringCast_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RotateTowardsAimDirectionDuringCastActive>()
		local24[0] = componentType2
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant68 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant68' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForInitializeRotateDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RotateTowardsAimDirectionDuringCastActive>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_InitializeRotateDuringCast_RunWithoutJobSystem_0000016F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000178$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


