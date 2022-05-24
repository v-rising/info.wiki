Type: ReservedEnemyTeamSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem
	System.Void OnCreate()
		ulong local1 = 0

		..ctor()
		ulong local3 = 0
		this._ReservedEnemyColorIndexArray = local1

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem
	System.Void OnDestroy()
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		Unity.Collections.NativeArray`1<ProjectM.UI.ReservedEnemyTeamSystem/ReservedEnemyColorIndex> _ReservedEnemyColorIndexArray = this._ReservedEnemyColorIndexArray

		Unity.Core.TimeData time = base.Time
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ReservedEnemyColorIndex_entityQuery = this.<>ReservedEnemyColorIndex_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ReservedEnemyColorIndex_profilerMarker = this.<>ReservedEnemyColorIndex_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex>()
		System.Int64 local28 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant22 != 0)
            goto INSN_18274755F
        endif

		if (local28 == 0)
            goto INSN_182747475
        endif
		System.UInt32 local30 = local28 - 1

		INSN_182747475:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local33 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local36 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1827474E1
        endif
		 += 8

		INSN_1827474E1:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex>(local33, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, JobRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local33) //(IntPtr markerPtr)

		if (constant36 != 0)
            goto INSN_18274756A
        endif

		.WriteToDisplayClass()
		return

		INSN_18274755F:

		INSN_18274756A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.ReservedEnemyTeamSystem.<>GetEntityQuery_ForReservedEnemyColorIndex_From()
		this.<>ReservedEnemyColorIndex_entityQuery = constant12
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant22 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ReservedEnemyColorIndex", {'constant22' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ReservedEnemyColorIndex_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local15 = 0

		jobRunWithoutJobSystemDelegate..ctor(local15, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant32 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UnreservedEnemyColorIndex", {'constant32' (constant value of type System.UInt16)}, local19, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UnreservedEnemyColorIndex_profilerMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForReservedEnemyColorIndex_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AssignTeamColor>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CharacterHUD>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CheckOnScreen>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem
	static System.Void Initialize$<>c__DisplayClass_ReservedEnemyColorIndex_RunWithoutJobSystem_000003CE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem
	static System.Void Initialize$<>c__DisplayClass_UnreservedEnemyColorIndex_RunWithoutJobSystem_000003D6$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


