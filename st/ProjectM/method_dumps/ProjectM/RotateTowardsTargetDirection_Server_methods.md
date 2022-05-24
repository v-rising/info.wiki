Type: RotateTowardsTargetDirection_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.SyncedServerDebugSettings>()

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		this._IsServer = isServerWorld
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server
	System.Void OnUpdate()
		System.Int32 112 = 112
		ulong local3 = 0

		ProjectM.SyncedServerDebugSettings singleton = .GetSingleton<ProjectM.SyncedServerDebugSettings>()
		System.Boolean allWaypointsUnlocked = singleton.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = singleton.EveryoneIsAdmin
		System.Boolean _Initialized = singleton._Initialized

		if (_Initialized == False)

		    Unity.Core.TimeData time = base.Time
		    System.Single deltaTime = time.DeltaTime
		    System.Boolean _IsServer = this._IsServer

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 112 = 112

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local18 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant24 != 0)
                goto INSN_184A0E355
            endif

		    .WriteToDisplayClass()
		endif
        
		return

		INSN_184A0E355:



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.RotateTowardsTargetDirection_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant10
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.RotateTowardsTargetDirection_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant20 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant20' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SyncedServerDebugSettings>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_SyncedServerDebugSettings_22 = constant27
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[7]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.MoveEntity>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityAimData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TargetDirection>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityInput>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkInterpolated_Shared>()
		local4[6] = componentType7
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local12[0] = componentType8
		entityQueryDesc.None = local12

		[instruction error - managed method being called is null]
		componentSystem. = constant50
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsTargetDirection_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001022$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


