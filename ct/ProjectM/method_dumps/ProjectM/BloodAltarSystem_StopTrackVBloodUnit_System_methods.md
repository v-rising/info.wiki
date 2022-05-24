Type: BloodAltarSystem_StopTrackVBloodUnit_System


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.DestroyBarrier existingSystem = world.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StopTrackVBloodUnitEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		this._EventQuery = constant19

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.DestroyBarrier _DestroyBarrier = this._DestroyBarrier

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		while (local2 < )
		    local2 += local2

		    this.HandleEvent()
		    local2 += 1
		endwhile
        

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)
		throw new System.MissingMethodException()

		if (local14 != 0)
            goto INSN_181DF55DE
        endif
		return

		INSN_181DF55DE:



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System
	System.Void HandleEvent(ProjectM.Network.FromCharacter fromCharacter, EntityCommandBufferSafe destroyCommandBuffer)
		. = 18446744073709551614
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>HandleEvent_LambdaJob0_entityQuery = this.<>HandleEvent_LambdaJob0_entityQuery
		ulong local13 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>HandleEvent_LambdaJob0_profilerMarker = this.<>HandleEvent_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0>(local9, <>HandleEvent_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant16 != 0)
            goto INSN_181DF508F
        endif

		[instruction error - managed method being called is null]
		return

		INSN_181DF508F:



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>HandleEvent_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System/ProjectM.<>c__DisplayClass_HandleEvent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleEvent_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleEvent_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleEvent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodAltarSystem_StopTrackVBloodUnit_System
	static System.Void Initialize$<>c__DisplayClass_HandleEvent_LambdaJob0_RunWithoutJobSystem_00000771$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


