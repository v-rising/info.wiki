Type: OpenDoorsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionDetectionSystem_Server existingSystem = world.GetExistingSystem<ProjectM.CollisionDetectionSystem_Server>()
		this._CollisionDetectionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem
	System.Void OnUpdate()
		ulong local6 = 0
		ProjectM.CollisionDetectionSystem_Server _CollisionDetectionSystem = this._CollisionDetectionSystem

		ProjectM.CollisionDetection collisionDetectionAndComplete = .GetCollisionDetectionAndComplete()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CloseDoors_entityQuery = this.<>CloseDoors_entityQuery
		ulong local18 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CloseDoors_profilerMarker = this.<>CloseDoors_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors>()
		System.Int64 local24 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant25 != 0)
            goto INSN_180CDDDCA
        endif

		if (local24 == 0)
            goto INSN_180CDDCBE
        endif
		System.UInt32 local26 = local24 - 1

		INSN_180CDDCBE:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local33 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_180CDDD35
        endif
		 += 8

		INSN_180CDDD35:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant41 != 0)
            goto INSN_180CDDDD5
        endif

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_180CDDDCA:

		INSN_180CDDDD5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.OpenDoorsBuffer>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.OpenDoors>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>CloseDoors_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CloseDoors.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CloseDoors", {'constant45' (constant value of type System.UInt16)}, local18, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CloseDoors_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.Gameplay.Systems.OpenDoorsSystem.<>GetEntityQuery_ForOpenDoors_From()
		this.<>OpenDoors_entityQuery = constant47
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local26 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local26, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.OpenDoorsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OpenDoors.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant57 = 1
		ulong local30 = 0
		ulong local31 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OpenDoors", {'constant57' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OpenDoors_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCloseDoors_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.OpenDoorsBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.OpenDoors>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOpenDoors_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.OpenDoorsBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.OpenDoors>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem
	static System.Void Initialize$<>c__DisplayClass_CloseDoors_RunWithoutJobSystem_000015A5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OpenDoorsSystem
	static System.Void Initialize$<>c__DisplayClass_OpenDoors_RunWithoutJobSystem_000015AE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


