Type: <>c__DisplayClass_ReservedEnemyColorIndex


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
	System.Void OriginalLambdaBody(ProjectM.CharacterHUD& hud, ProjectM.Team& team, ProjectM.CheckOnScreen& checkOnScreen)

		if (checkOnScreen.IsOnScreen != False)

		    if (hud.TeamType == 2)
		          = team.

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        if (hud.TeamType < 2)
		            syncedEntityOrNull += 1
		        endif
                
		        System.Int32 local7 = syncedEntityOrNull.Index

		        System.Boolean boolean = .HasComponent(syncedEntityOrNull) //(Entity entity)

		        if (boolean == False)
                    goto INSN_181B51323
                endif

		        ProjectM.Network.NetworkId item = .Item

		        if (boolean >= False)
                    goto INSN_181B51323
                endif
		        item += 1

		        INSN_181B51323:
		        System.Int32 local10 = item.Index
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if (constant11 != 0)
                    goto INSN_181B5148B
                endif
		        ulong local14 = 0

		        if (this.s_RunWithoutJobSystemDelegateFieldBurst <= local14)
                    goto INSN_181B51403
                endif

		        if (item == 0)
                    goto INSN_181B513F1
                endif
		          = team.

		        System.Boolean isAllies = .IsAllies()

		        if (isAllies != False)
                    goto INSN_181B51457
                endif

		        INSN_181B513F1:
		        local14 += 1
		        local14 += 36

		        INSN_181B51403:
		          = team.
		        hud.EnemyColorTeamIndex = item

		        INSN_181B51457:
		        System.Single currentTime = this.currentTime
		        hud.EnemyColorTeamIndex = local14
		        System.Int32 0 = 0

		        INSN_181B5148B:
		          = team.
		        ulong local23 = 0

		        System.Boolean isAllies2 = .IsAllies()

		        if (isAllies2 != False)
                    goto INSN_181B516E3
                endif
		          = this.
		        ulong local26 = 0

		        if (local23 <= 0)
                    goto INSN_181B515FC
                endif

		        if (isAllies2 == local26)
                    goto INSN_181B51596
                endif
		          = team.
		        ulong local28 = 0

		        System.Boolean isAllies3 = .IsAllies()

		        if (isAllies3 != False)
                    goto INSN_181B51652
                endif

		        INSN_181B51596:
		          = this.
		        local26 += 1
		        local26 += 36

		        if (local28 <= 0)
                    goto INSN_181B515FC
                endif
		        System.Int32 0 = 0

		        if (local28 >= 0)
                    goto INSN_181B515C5
                endif
		         += 1

		        INSN_181B515C5:
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if (isAllies3 == False)
                    goto INSN_181B51689
                endif
		        local26 += 1

		        INSN_181B515FC:
		        local26. = isAllies3

		        System.Boolean boolean2 = this.HasComponent(local14) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_181B51709
                endif

		        ProjectM.Network.NetworkId item2 = this.Item

		        if (boolean2 >= False)
                    goto INSN_181B5164A
                endif
		        item2 += 1

		        INSN_181B5164A:
		        local26. = item2

		        INSN_181B51652:
		        local26. = local26
		        System.Int32 0 = 0

		        INSN_181B51689:
		        local26. = local14
		          = team.

		        INSN_181B516E3:
		        local26. = item
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
	System.Void ReadFromDisplayClass(ProjectM.UI.ReservedEnemyTeamSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeArray`1<ProjectM.UI.ReservedEnemyTeamSystem/ReservedEnemyColorIndex> reservedEnemyColorIndexArray = displayClass.reservedEnemyColorIndexArray
		System.Single currentTime = displayClass.currentTime
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.currentTime = currentTime
		this.reservedEnemyColorIndexArray = reservedEnemyColorIndexArray
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		this.teamChecker._TeamsChecked = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
	System.Void WriteToDisplayClass(ProjectM.UI.ReservedEnemyTeamSystem/<>c__DisplayClass5_0& displayClass)
		System.Single currentTime = this.currentTime
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.currentTime = currentTime
		displayClass.reservedEnemyColorIndexArray = constant1
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.teamChecker = teamChecker
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CharacterHUD characterHUD = runtimes.For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)

		    ProjectM.CheckOnScreen checkOnScreen = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
	System.Void ScheduleTimeInitialize(ProjectM.UI.ReservedEnemyTeamSystem componentSystem, ProjectM.UI.ReservedEnemyTeamSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ReservedEnemyTeamSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_NetworkId_0 = constant10
		this._ComponentDataFromEntity_NetworkId_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex/ProjectM.UI.RunWithoutJobSystem_000003CE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex <>c__DisplayClass_ReservedEnemyColorIndex = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_ReservedEnemyColorIndex>()
		return


