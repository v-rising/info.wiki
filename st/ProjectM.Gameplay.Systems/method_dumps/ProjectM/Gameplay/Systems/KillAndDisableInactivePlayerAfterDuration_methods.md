Type: KillAndDisableInactivePlayerAfterDuration


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local2 = 0
		this._EntitiesToDestroy = local1
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._EntitiesToDisable = local2

		Unity.Entities.World world = base.World

		ProjectM.StartSimulationGroupBarrier existingSystem = world.GetExistingSystem<ProjectM.StartSimulationGroupBarrier>()
		this._StartSimulationGroupBarrier = existingSystem
		Unity.Entities.EntityQuery _Query = this._Query

		base.RequireForUpdate(_Query) //(EntityQuery query)

		base.RequireSingletonForUpdate<ProjectM.ServerTime>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		System.Int32 88 = 88
		ulong local5 = 0

		ProjectM.ServerGameSettings serverGameSettings = ProjectM.SettingsManager.ServerGameSettings
		System.Boolean inactivityKillEnabled = serverGameSettings.InactivityKillEnabled
		ulong local8 = 0

		ProjectM.ServerGameSettings serverGameSettings2 = ProjectM.SettingsManager.ServerGameSettings
		System.Boolean disableDisconnectedDeadEnabled = serverGameSettings2.DisableDisconnectedDeadEnabled

		if ( == local3)

		    if (disableDisconnectedDeadEnabled != False)
		    endif
            

		    Unity.Core.TimeData time = base.Time
		    System.Single deltaTime = time.DeltaTime

		    ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()
		    ulong local15 = 0

		    ProjectM.ServerGameSettings serverGameSettings3 = ProjectM.SettingsManager.ServerGameSettings
		    System.Int32 inactivityKillTimeMin = serverGameSettings3.InactivityKillTimeMin
		    ulong local18 = 0

		    ProjectM.ServerGameSettings serverGameSettings4 = ProjectM.SettingsManager.ServerGameSettings
		    System.Int32 inactivityKillTimeMax = serverGameSettings4.InactivityKillTimeMax
		    ulong local21 = 0

		    ProjectM.ServerGameSettings serverGameSettings5 = ProjectM.SettingsManager.ServerGameSettings
		    System.Int32 inactivityKillSafeTimeAddition = serverGameSettings5.InactivityKillSafeTimeAddition
		    ulong local24 = 0

		    ProjectM.ServerGameSettings serverGameSettings6 = ProjectM.SettingsManager.ServerGameSettings

		    System.Single single = System.Math.Max()
		    ulong local29 = 0

		    ProjectM.ServerGameSettings serverGameSettings7 = ProjectM.SettingsManager.ServerGameSettings
		    System.Int32 disableDisconnectedDeadTimer = serverGameSettings7.DisableDisconnectedDeadTimer
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _EntitiesToDestroy = this._EntitiesToDestroy
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _EntitiesToDisable = this._EntitiesToDisable

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local43 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		    ulong local48 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant40 != 0)
                goto INSN_1810A9517
            endif

		    .WriteToDisplayClass()

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1810A9401
            endif

		    System.Int32 length2 = .Length

		    if (local48 >= length2)
                goto INSN_1810A938A
            endif

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.Entity item2 = .Item

		    ProjectM.StatChangeSystem.KillEntity()
		    local48 += 1

		    INSN_1810A938A:

		    UnityEngine.Debug.LogException()
		    ulong local59 = 0

		    .Clear()

		    INSN_1810A9401:

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_1810A94F3
            endif

		    System.Int32 length4 = .get_Length()

		    System.Int32 length5 = .Length

		    if (local59 >= length5)
                goto INSN_1810A948D
            endif

		    Unity.Entities.Entity item3 = .Item

		    ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration.DisableEntity()
		    local59 += 1

		    INSN_1810A948D:

		    UnityEngine.Debug.LogException(local3) //(Exception exception)

		    .Clear()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1810A9517:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration
	static System.Void DisableEntity(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, EntityCommandBufferSafe commandBuffer)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)
		ulong local5 = 0

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1810A8B3F
            endif

		    Unity.Entities.LinkedEntityGroup item = .Item

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'DisabledDueToInactivity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		    ulong local18 = 0

		    ..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		    commandBuffer.AddComponent()
		    local5 += 1

		    System.Int32 length2 = .Length
		else

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'DisabledDueToInactivity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		    ulong local30 = 0

		    ..ctor(componentType3, componentType4) //(ComponentType a, ComponentType b)

		    commandBuffer.AddComponent()
		endif
        

		System.Boolean boolean2 = commandBuffer.HasComponent<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1810A8CBA
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = commandBuffer.GetBuffer<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		System.Int32 length3 = commandBuffer.Length

		if (length3 <= 0)
            goto INSN_1810A8CBA
        endif

		T item2 = commandBuffer.Item
		  = .

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'DisabledDueToInactivity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		ulong local45 = 0

		..ctor(componentType5, componentType6) //(ComponentType a, ComponentType b)

		commandBuffer.AddComponent()
		local5 += 1

		System.Int32 length4 = commandBuffer.Length

		INSN_1810A8CBA:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant10
		this._Query = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_25 = constant28
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.DisconnectedTimer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.IsConnected>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000153D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


