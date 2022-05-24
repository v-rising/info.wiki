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
                goto INSN_18447398F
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
                        goto INSN_1844738B7
                    endif

		            INSN_1844738B7:
		              = .
		              = local12.

		            T item2 = teamChecker.Item

		            if ( != 1)
                        goto INSN_184473902
                    endif

		            INSN_184473902:

		            if ( != 1)
                        goto INSN_184473913
                    endif

		            INSN_184473913:
		              = .
		              = .

		            if (item2 != 0)
                        goto INSN_18447398F
                    endif
		            local12 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        ulong local19 = 0
		        return local19

		        INSN_18447398F:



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
                    goto INSN_184475658
                endif
		        local11 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local19 = 0
		    return local19

		    INSN_184475658:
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
                    goto INSN_184473052
                endif

		        INSN_184473052:
		          = local10.
		          = local7.
		        ulong local11 = 0

		        [instruction error - managed method being called is null]
		        ulong local12 = 0

		        [instruction error - managed method being called is null]

		        if (local10 == 0)
                    goto INSN_1844730C6
                endif

		        System.Boolean local13 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		        if (local13 != False)
                    goto INSN_1844730C6
                endif

		        output.Add()
		    endif
            
		    ulong local14 = 0

		    System.Boolean local15 = teamChecker.HasTeamAllies(teamEntity) //(Entity entity)

		    if (local15 == False)
                goto INSN_184473211
            endif
		    ulong local16 = 0

		    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> local17 = teamChecker.GetTeamAllies()

		    System.Int32 local18 = teamChecker.Length

		    if (local18 <= 0)
                goto INSN_184473211
            endif

		    T local19 = teamChecker.Item
		      = .

		    if ( != 1)
                goto INSN_184473152
            endif

		    INSN_184473152:

		    if ( != 1)
                goto INSN_184473163
            endif

		    INSN_184473163:
		      = .
		      = local5.

		    T local20 = teamChecker.Item

		    if ( != 1)
                goto INSN_1844731B4
            endif

		    INSN_1844731B4:

		    if ( != 1)
                goto INSN_1844731C5
            endif

		    INSN_1844731C5:



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void AddAllies(T& teamChecker, EntityCommandBufferSafe commandBuffer, ProjectM.Team teamA, ProjectM.Team teamB)

		if ( == 0)
		      = teamA.

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_184471F6A
            endif

		    INSN_184471F6A:
		      = teamA.
		      = teamB.

		    if ( != 1)
                goto INSN_184471FC5
            endif

		    INSN_184471FC5:

		    if ( != 1)
                goto INSN_184471FD6
            endif

		    INSN_184471FD6:
		      = teamB.
		      = teamB.
		      = teamA.

		    if ( != 1)
                goto INSN_184472020
            endif

		    INSN_184472020:

		    if ( != 1)
                goto INSN_184472036
            endif

		    INSN_184472036:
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
            goto INSN_1844749D1
        endif

		.RemoveAt(length2) //(Int32 index)

		INSN_1844749D1:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Void AddAllies(T& teamChecker, EntityCommandBufferSafe commandBuffer, ProjectM.Team teamA, Unity.Entities.Entity teamBEntity)

		if ( == 0)
		      = teamA.

		    if ( == 1)
		    endif
            

		    if ( != 1)
                goto INSN_1844721FA
            endif

		    INSN_1844721FA:
		      = teamA.

		    if ( != 1)
                goto INSN_184472244
            endif

		    INSN_184472244:

		    if ( != 1)
                goto INSN_18447225A
            endif

		    INSN_18447225A:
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
                goto INSN_18447256A
            endif

		    INSN_18447256A:
		      = teamAEntity.

		    if ( != 1)
                goto INSN_1844725B4
            endif

		    INSN_1844725B4:

		    if ( != 1)
                goto INSN_1844725CA
            endif

		    INSN_1844725CA:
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
                goto INSN_184474E8E
            endif

		    INSN_184474E8E:
		      = teamA.
		      = teamB.

		    if ( != 1)
                goto INSN_184474EEC
            endif

		    INSN_184474EEC:

		    if ( != 1)
                goto INSN_184474EFD
            endif

		    INSN_184474EFD:
		      = teamB.
		      = teamB.
		      = teamA.

		    if ( != 1)
                goto INSN_184474F3E
            endif

		    INSN_184474F3E:

		    if ( != 1)
                goto INSN_184474F55
            endif

		    INSN_184474F55:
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
                goto INSN_18447513D
            endif

		    INSN_18447513D:
		      = teamA.

		    if ( != 1)
                goto INSN_18447517E
            endif

		    INSN_18447517E:

		    if ( != 1)
                goto INSN_184475197
            endif

		    INSN_184475197:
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
                goto INSN_18447501D
            endif

		    INSN_18447501D:
		      = teamAEntity.

		    if ( != 1)
                goto INSN_18447505E
            endif

		    INSN_18447505E:

		    if ( != 1)
                goto INSN_184475077
            endif

		    INSN_184475077:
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
                goto INSN_184474CA8
            endif

		    INSN_184474CA8:
		      = .
		      = length.

		    T item2 = teamChecker.Item

		    [instruction error - managed method being called is null]

		    if (item2 == 0)
                goto INSN_184474CEE
            endif

		    .RemoveAtSwapBack(length) //(Int32 index)

		    INSN_184474CEE:

		    Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer2 = .GetBuffer<ProjectM.TeamAllies>()

		    System.Int32 length2 = .Length
		    length = length2

		    T item3 = .Item
		      = .

		    if ( != 1)
                goto INSN_184474D86
            endif

		    INSN_184474D86:

		    if ( != 1)
                goto INSN_184474D97
            endif

		    INSN_184474D97:
		      = teamB.
		      = .
		      = length.

		    T item4 = teamChecker.Item

		    [instruction error - managed method being called is null]

		    if (item4 == 0)
                goto INSN_184474DDD
            endif

		    .RemoveAtSwapBack(length) //(Int32 index)

		    INSN_184474DDD:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamCheckerFunctions`1
	static System.Boolean HasUnitRelation(T& teamChecker, ProjectM.UnitRelation relation, ProjectM.Faction faction, ProjectM.Faction otherFaction, ProjectM.Team team, ProjectM.Team otherTeam)
		System.Int32 local6 = relation.value__

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1844735A6
        endif

		INSN_1844735A6:
		  = faction.

		if ( == 0)
            goto INSN_1844735EE
        endif

		if (local6 == 0)
            goto INSN_1844735E4
        endif

		System.Boolean isHostileTowards = teamChecker.IsHostileTowards()

		INSN_1844735E4:

		System.Boolean isFriendlyTowards = teamChecker.IsFriendlyTowards()

		INSN_1844735EE:
		  = isFriendlyTowards.

		if (local6 == 0)
            goto INSN_18447367D
        endif

		if ( != 1)
            goto INSN_184473641
        endif

		INSN_184473641:

		if ( != 1)
            goto INSN_184473652
        endif

		INSN_184473652:
		  = isFriendlyTowards.
		  = otherFaction.
		System.Boolean local10 = isFriendlyTowards == False

		INSN_18447367D:

		if ( != 1)
            goto INSN_1844736B8
        endif

		INSN_1844736B8:

		if ( != 1)
            goto INSN_1844736C9
        endif

		INSN_1844736C9:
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


