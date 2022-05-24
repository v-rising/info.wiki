Type: CharacterHudProgressBarSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		ulong local4 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 288
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 152
		ulong local8 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local9 = base.Entities
		ulong local10 = 0
		ulong local11 = 0

		.ScheduleTimeInitialize(this) //(CharacterHudProgressBarSystem componentSystem)
		ulong local12 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local13 = this.<>ClearCharacterHudProgressBarData_entityQuery
		ulong local14 = 0

		System.Boolean local15 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local15 != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local16 = ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local17 = 0
		Unity.Profiling.ProfilerMarker local18 = this.<>ClearCharacterHudProgressBarData_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData>(local10, local13, local16) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local20 = 1
		ulong local21 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant18 != 0)
            goto INSN_1827132C0
        endif

		if (local20 == 0)
            goto INSN_18271311D
        endif
		System.UInt32 local22 = local20 - 1

		INSN_18271311D:
		ulong local23 = 0

		ProjectM.TeamCheckerMain local24 = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local26 = local24._TeamsChecked
		Unity.Collections.Allocator local27 = local24._TeamsChecked.m_DeprecatedAllocator



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	static System.Boolean PassesFilterRequirements(ProjectM.TeamCheckerMain& teamChecker, ProjectM.UI.UIDataSystem/LocalUserData& localUserData, ProjectM.UI.UseCharacterHudProgressBar& useCharacterHudProgressBar)

		System.Boolean hasLocalUser = localUserData.HasLocalUser

		if (hasLocalUser != False)

		    if (useCharacterHudProgressBar.ShowFilter > 1)
		        Unity.Entities.Entity controlledEntity = localUserData.ControlledEntity

		        [instruction error - managed method being called is null]

		        if (hasLocalUser != False)
                    goto INSN_1827134EA
                endif
		    endif
            

		    if (useCharacterHudProgressBar.ShowFilter <= 8)
                goto INSN_18271334E
            endif
		    Unity.Entities.Entity controlledEntity2 = localUserData.ControlledEntity

		    [instruction error - managed method being called is null]

		    if (hasLocalUser != False)
                goto INSN_1827134EA
            endif

		    INSN_18271334E:

		    if (useCharacterHudProgressBar.ShowFilter <= 2)
                goto INSN_1827133D8
            endif

		    System.Boolean boolean = teamChecker.HasTeam()

		    if (boolean == False)
                goto INSN_1827133D8
            endif
		      = localUserData.

		    ProjectM.Team team = teamChecker.GetTeam()
		      = team.

		    System.Boolean isAllies = teamChecker.IsAllies()

		    if (isAllies != False)
                goto INSN_1827134EA
            endif

		    INSN_1827133D8:

		    if (useCharacterHudProgressBar.ShowFilter <= 4)
                goto INSN_182713462
            endif

		    System.Boolean boolean2 = teamChecker.HasTeam()

		    if (boolean2 == False)
                goto INSN_182713462
            endif
		      = localUserData.

		    ProjectM.Team team2 = teamChecker.GetTeam()
		      = team2.

		    System.Boolean isAllies2 = teamChecker.IsAllies()

		    if (isAllies2 == False)
                goto INSN_1827134EA
            endif

		    INSN_182713462:

		    if (useCharacterHudProgressBar.ShowFilter <= 16)
                goto INSN_1827134EE
            endif
		    Unity.Entities.Entity buffOwner = useCharacterHudProgressBar.BuffOwner

		    System.Boolean boolean3 = teamChecker.HasTeam(buffOwner) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1827134EE
            endif
		      = localUserData.

		    ProjectM.Team team3 = teamChecker.GetTeam()
		      = team3.

		    System.Boolean isAllies3 = teamChecker.IsAllies()

		    if (isAllies3 == False)
                goto INSN_1827134EE
            endif

		    INSN_1827134EA:
		else
		    ulong local33 = 0
		endif
        
		return local33



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHudProgressBar>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>ClearCharacterHudProgressBarData_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ClearCharacterHudProgressBarData", {'constant39' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ClearCharacterHudProgressBarData_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.CharacterHudProgressBarSystem.<>GetEntityQuery_ForUpdateCharacterHudProgressBarData_From()
		this.<>UpdateCharacterHudProgressBarData_entityQuery = constant41
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant51 = 1
		ulong local28 = 0
		ulong local29 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateCharacterHudProgressBarData", {'constant51' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateCharacterHudProgressBarData_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForClearCharacterHudProgressBarData_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHudProgressBar>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCharacterHudProgressBarData_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UseCharacterHudProgressBar>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LifeTime>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityCreator>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[5] = componentType6
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant40
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	static System.Void Initialize$<>c__DisplayClass_ClearCharacterHudProgressBarData_RunWithoutJobSystem_000003EB$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateCharacterHudProgressBarData_RunWithoutJobSystem_000003F4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


