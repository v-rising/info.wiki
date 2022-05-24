Type: TeamCheckerFunctions`1


	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean IsAllies(T& teamChecker, Unity.Entities.Entity selfEntity, Unity.Entities.Entity targetEntity)

		System.Boolean boolean = teamChecker.HasTeam(selfEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = teamChecker.HasTeam(targetEntity) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.Team team = .GetTeam()
		          = team.

		        ProjectM.Team team2 = .GetTeam()
		          = team2.

		        System.Boolean boolean3 = teamChecker.HasFaction(selfEntity) //(Entity entity)

		        if (boolean3 != False)

		            System.Boolean boolean4 = teamChecker.HasFaction(targetEntity) //(Entity entity)

		            if (boolean4 != False)

		                ProjectM.Faction faction = teamChecker.GetFaction(selfEntity) //(Entity entity)

		                ProjectM.Faction faction2 = teamChecker.GetFaction(targetEntity) //(Entity entity)

		                System.Boolean boolean5 = ProjectM.TeamCheckerFunctions`1<T>.HasUnitRelation()
		                return boolean5
		            endif
                    

		            System.Boolean isAllies = ProjectM.TeamCheckerFunctions`1<T>.IsAllies()
		        endif
                
		        ulong local27 = 0
		        return local27



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean IsAllies(T& teamChecker, ProjectM.Team team, ProjectM.Team targetTeam)
		ulong local3 = 0

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		[instruction error - managed method being called is null]

		if (syncedEntityOrNull2 == 0)
		      = team.

		    Unity.Entities.Entity entity = ProjectM.TeamCheckerFunctions`1<T>._GetTeamEntity()
		      = targetTeam.

		    Unity.Entities.Entity entity2 = ProjectM.TeamCheckerFunctions`1<T>._GetTeamEntity()
		      = .

		    .Clear()

		    System.Boolean isAllies_Recursive = ProjectM.TeamCheckerFunctions`1<T>.IsAllies_Recursive()
		else
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean IsAllies_Recursive(T& teamChecker, Unity.Collections.NativeList`1<Unity.Entities.Entity> teamsChecked, Unity.Entities.Entity team, Unity.Entities.Entity targetTeam)
		ulong local4 = 0

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		if (boolean == False)

		    teamsChecked.Add()

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_184F28DCF
            endif

		    System.Boolean boolean2 = teamChecker.HasTeamAllies()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> teamAllies = .GetTeamAllies()
		        ulong local12 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item
		              = .

		            if ( == 1)
		            endif
                    

		            if ( != 1)
                        goto INSN_184F28CF7
                    endif

		            INSN_184F28CF7:
		              = .
		              = local12.

		            T item2 = teamChecker.Item

		            if ( != 1)
                        goto INSN_184F28D42
                    endif

		            INSN_184F28D42:

		            if ( != 1)
                        goto INSN_184F28D53
                    endif

		            INSN_184F28D53:
		              = .
		              = .

		            if (item2 != 0)
                        goto INSN_184F28DCF
                    endif
		            local12 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        ulong local19 = 0
		        return local19

		        INSN_184F28DCF:



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean IsNeutral(T& teamChecker, ProjectM.Team team)
		  = team.

		Unity.Entities.Entity entity = ProjectM.TeamCheckerFunctions`1<T>._GetTeamEntity()

		System.Boolean boolean = teamChecker.HasNeutralTeam(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean IsUnit(T& teamChecker, ProjectM.Team team)
		  = team.

		Unity.Entities.Entity entity = ProjectM.TeamCheckerFunctions`1<T>._GetTeamEntity()

		System.Boolean boolean = teamChecker.HasUnitTeam(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean IsInClan(T& teamChecker, ProjectM.Team team)
		  = team.

		System.Boolean boolean = ProjectM.TeamCheckerFunctions`1<T>.TryGetClanEntity()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean TryGetClanEntity(T& teamChecker, ProjectM.Team team, Unity.Entities.Entity& clanEntity)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]
		clanEntity.Index = local3
		  = team.

		Unity.Entities.Entity entity = ProjectM.TeamCheckerFunctions`1<T>._GetTeamEntity()

		System.Boolean boolean = teamChecker.HasTeamAllies(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> teamAllies = .GetTeamAllies()
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        Unity.Entities.Entity entity2 = ProjectM.TeamCheckerFunctions`1<T>._GetEntity()

		        System.Boolean boolean2 = teamChecker.HasClanTeam(entity2) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_184F299A8
                endif
		        local11 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local19 = 0
		    return local19

		    INSN_184F299A8:
		    clanEntity.Index = entity



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Int32 GetAlliedUsersCount(T& teamChecker, ProjectM.Team team)
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		  = team.

		ProjectM.TeamCheckerFunctions`1<T>.GetAlliedUsers()

		System.Int32 length = .Length

		.Dispose()
		return length



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Int32 GetAlliedUsersCount(T& teamChecker, Unity.Entities.Entity teamEntity)
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		ProjectM.TeamCheckerFunctions`1<T>.GetAlliedUsers()

		System.Int32 length = .Length

		.Dispose()
		return length



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void GetAlliedUsers(T& teamChecker, ProjectM.Team team, Unity.Collections.NativeList`1<Unity.Entities.Entity> output)
		  = team.

		Unity.Entities.Entity entity = ProjectM.TeamCheckerFunctions`1<T>._GetTeamEntity()

		ProjectM.TeamCheckerFunctions`1<T>.GetAlliedUsers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void GetAlliedUsers(T& teamChecker, Unity.Entities.Entity teamEntity, Unity.Collections.NativeList`1<Unity.Entities.Entity> output)
		  = .

		.Clear()

		ProjectM.TeamCheckerFunctions`1<T>.GetAlliedUsers_Recursive()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void GetAlliedUsers_Recursive(T& teamChecker, Unity.Entities.Entity teamEntity, Unity.Collections.NativeList`1<Unity.Entities.Entity> output, Unity.Collections.NativeList`1<Unity.Entities.Entity> teamsChecked)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean local6 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		if (local6 == False)

		    teamsChecked.Add()
		    ulong local7 = 0

		    System.Boolean local8 = teamChecker.HasUserTeam(teamEntity) //(Entity entity)

		    if (local8 != False)
		        ulong local9 = 0

		        ProjectM.UserTeam local10 = teamChecker.GetUserTeam()
		          = local10.

		        if ( == 1)
		        endif
                

		        if ( != 1)
                    goto INSN_184F28872
                endif

		        INSN_184F28872:
		          = local10.
		          = local7.
		        ulong local11 = 0

		        [instruction error - managed method being called is null]
		        ulong local12 = 0

		        [instruction error - managed method being called is null]

		        if (local10 == 0)
                    goto INSN_184F288E6
                endif

		        System.Boolean local13 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		        if (local13 != False)
                    goto INSN_184F288E6
                endif

		        output.Add()
		    endif
            
		    ulong local14 = 0

		    System.Boolean local15 = teamChecker.HasTeamAllies(teamEntity) //(Entity entity)

		    if (local15 == False)
                goto INSN_184F28A31
            endif
		    ulong local16 = 0

		    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> local17 = teamChecker.GetTeamAllies()

		    System.Int32 local18 = teamChecker.Length

		    if (local18 <= 0)
                goto INSN_184F28A31
            endif

		    T local19 = teamChecker.Item
		      = .

		    if ( != 1)
                goto INSN_184F28972
            endif

		    INSN_184F28972:

		    if ( != 1)
                goto INSN_184F28983
            endif

		    INSN_184F28983:
		      = .
		      = local5.

		    T local20 = teamChecker.Item

		    if ( != 1)
                goto INSN_184F289D4
            endif

		    INSN_184F289D4:

		    if ( != 1)
                goto INSN_184F289E5
            endif

		    INSN_184F289E5:



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void AddAllies(T& teamChecker, EntityCommandBufferSafe commandBuffer, ProjectM.Team teamA, ProjectM.Team teamB)

		if ( == 0)
		      = teamA.

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_184E1984A
            endif

		    INSN_184E1984A:
		      = teamA.
		      = teamB.

		    if ( != 1)
                goto INSN_184E198A5
            endif

		    INSN_184E198A5:

		    if ( != 1)
                goto INSN_184E198B6
            endif

		    INSN_184E198B6:
		      = teamB.
		      = teamB.
		      = teamA.

		    if ( != 1)
                goto INSN_184E19900
            endif

		    INSN_184E19900:

		    if ( != 1)
                goto INSN_184E19916
            endif

		    INSN_184E19916:
		      = commandBuffer.
		      = commandBuffer.
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void LeaveClan(T& teamChecker, Unity.Entities.Entity clanEntity, Unity.Entities.Entity source)
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> teamAllies = .GetTeamAllies()

		System.Int32 length = .Length

		T item = .Item
		  = .

		[instruction error - managed method being called is null]

		if (item != 0)

		    .RemoveAt(length) //(Int32 index)
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> teamAllies2 = .GetTeamAllies()

		System.Int32 length2 = .Length

		T item2 = .Item
		  = .

		[instruction error - managed method being called is null]

		if (item2 == 0)
            goto INSN_184F29511
        endif

		.RemoveAt(length2) //(Int32 index)

		INSN_184F29511:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void AddAllies(T& teamChecker, EntityCommandBufferSafe commandBuffer, ProjectM.Team teamA, Unity.Entities.Entity teamBEntity)

		if ( == 0)
		      = teamA.

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_184E19ADA
            endif

		    INSN_184E19ADA:
		      = teamA.

		    if ( != 1)
                goto INSN_184E19B24
            endif

		    INSN_184E19B24:

		    if ( != 1)
                goto INSN_184E19B3A
            endif

		    INSN_184E19B3A:
		      = commandBuffer.
		      = commandBuffer.
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void AddAllies(T& teamChecker, EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity teamAEntity, ProjectM.Team teamB)

		if ( == 0)
		      = teamB.

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_184E19BFA
            endif

		    INSN_184E19BFA:
		      = teamAEntity.

		    if ( != 1)
                goto INSN_184E19C44
            endif

		    INSN_184E19C44:

		    if ( != 1)
                goto INSN_184E19C5A
            endif

		    INSN_184E19C5A:
		      = commandBuffer.
		      = commandBuffer.
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void AddAllies(T& teamChecker, EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity teamAEntity, Unity.Entities.Entity teamBEntity)

		if ( == 0)

		    [instruction error - managed method being called is null]

		    commandBuffer.AppendToBuffer<ProjectM.TeamAllies>()

		    [instruction error - managed method being called is null]

		    commandBuffer.AppendToBuffer<ProjectM.TeamAllies>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void AddAllies(T& teamChecker, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamAEntity, Unity.Entities.Entity teamBEntity)
		ulong local4 = 0

		if ( == local4)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer = .GetBuffer<ProjectM.TeamAllies>()

		    [instruction error - managed method being called is null]
		    System.Int32 m_InternalCapacity = buffer.m_InternalCapacity

		    System.Int32 int32 = .Add()

		    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer2 = .GetBuffer<ProjectM.TeamAllies>()

		    [instruction error - managed method being called is null]
		    System.Int32 m_InternalCapacity2 = buffer2.m_InternalCapacity

		    System.Int32 int322 = .Add()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void RemoveAllies(T& teamChecker, Unity.Entities.EntityManager entityManager, ProjectM.Team teamA, ProjectM.Team teamB)

		if ( == 0)
		      = teamA.

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_184E1B36E
            endif

		    INSN_184E1B36E:
		      = teamA.
		      = teamB.

		    if ( != 1)
                goto INSN_184E1B3CC
            endif

		    INSN_184E1B3CC:

		    if ( != 1)
                goto INSN_184E1B3DD
            endif

		    INSN_184E1B3DD:
		      = teamB.
		      = teamB.
		      = teamA.

		    if ( != 1)
                goto INSN_184E1B41E
            endif

		    INSN_184E1B41E:

		    if ( != 1)
                goto INSN_184E1B435
            endif

		    INSN_184E1B435:
		      = teamB.
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void RemoveAllies(T& teamChecker, Unity.Entities.EntityManager entityManager, ProjectM.Team teamA, Unity.Entities.Entity teamBEntity)

		if ( == 0)
		      = teamA.

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_184E1B24D
            endif

		    INSN_184E1B24D:
		      = teamA.

		    if ( != 1)
                goto INSN_184E1B28E
            endif

		    INSN_184E1B28E:

		    if ( != 1)
                goto INSN_184E1B2A7
            endif

		    INSN_184E1B2A7:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void RemoveAllies(T& teamChecker, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamAEntity, ProjectM.Team teamB)

		if ( == 0)
		      = teamB.

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_184E1B4FD
            endif

		    INSN_184E1B4FD:
		      = teamAEntity.

		    if ( != 1)
                goto INSN_184E1B53E
            endif

		    INSN_184E1B53E:

		    if ( != 1)
                goto INSN_184E1B557
            endif

		    INSN_184E1B557:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void RemoveAllies(T& teamChecker, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity teamA, Unity.Entities.Entity teamB)
		ulong local4 = 0

		if ( == local4)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer = .GetBuffer<ProjectM.TeamAllies>()

		    System.Int32 length = .Length

		    T item = .Item
		      = .

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_184F29658
            endif

		    INSN_184F29658:
		      = .
		      = length.

		    T item2 = teamChecker.Item

		    [instruction error - managed method being called is null]

		    if (item2 == 0)
                goto INSN_184F2969E
            endif

		    .RemoveAtSwapBack(length) //(Int32 index)

		    INSN_184F2969E:

		    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer2 = .GetBuffer<ProjectM.TeamAllies>()

		    System.Int32 length2 = .Length
		    length = length2

		    T item3 = .Item
		      = .

		    if ( != 1)
                goto INSN_184F29736
            endif

		    INSN_184F29736:

		    if ( != 1)
                goto INSN_184F29747
            endif

		    INSN_184F29747:
		      = teamB.
		      = .
		      = length.

		    T item4 = teamChecker.Item

		    [instruction error - managed method being called is null]

		    if (item4 == 0)
                goto INSN_184F2978D
            endif

		    .RemoveAtSwapBack(length) //(Int32 index)

		    INSN_184F2978D:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean HasUnitRelation(T& teamChecker, ProjectM.UnitRelation relation, ProjectM.Faction faction, ProjectM.Faction otherFaction, ProjectM.Team team, ProjectM.Team otherTeam)
		System.Int32 local6 = relation.value__

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184E1A5D6
        endif

		INSN_184E1A5D6:
		  = faction.

		if ( == 0)
            goto INSN_184E1A61E
        endif

		if (local6 == 0)
            goto INSN_184E1A614
        endif

		System.Boolean isHostileTowards = teamChecker.IsHostileTowards()

		INSN_184E1A614:

		System.Boolean isFriendlyTowards = teamChecker.IsFriendlyTowards()

		INSN_184E1A61E:
		  = isFriendlyTowards.

		if (local6 == 0)
            goto INSN_184E1A6AD
        endif

		if ( != 1)
            goto INSN_184E1A671
        endif

		INSN_184E1A671:

		if ( != 1)
            goto INSN_184E1A682
        endif

		INSN_184E1A682:
		  = isFriendlyTowards.
		  = otherFaction.
		System.Boolean local10 = isFriendlyTowards == False

		INSN_184E1A6AD:

		if ( != 1)
            goto INSN_184E1A6E8
        endif

		INSN_184E1A6E8:

		if ( != 1)
            goto INSN_184E1A6F9
        endif

		INSN_184E1A6F9:
		  = local10.
		  = otherFaction.
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static Unity.Entities.Entity _GetTeamEntity(T& teamChecker, ProjectM.Team team)
		  = team.

		Unity.Entities.Entity entity = ProjectM.TeamCheckerFunctions`1<T>._GetEntity()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static Unity.Entities.Entity _GetEntity(T& teamChecker, ProjectM.NetworkedEntity networkedEntity)

		if ( != 0)

		    Unity.Entities.Entity syncedEntityOrNull = networkedEntity.GetSyncedEntityOrNull()
		    return syncedEntityOrNull
		endif
        
		Unity.Entities.Entity _Entity = networkedEntity._Entity
		return _Entity


