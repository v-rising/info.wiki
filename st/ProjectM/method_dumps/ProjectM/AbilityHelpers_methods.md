Type: AbilityHelpers


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static Unity.Entities.Entity GetCurrentAbilityEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> abilities, Unity.Entities.Entity abilityGroupEntity)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<ProjectM.AbilityGroupComboState>(abilityGroupEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.AbilityGroupComboState componentData = .GetComponentData<ProjectM.AbilityGroupComboState>(abilityGroupEntity) //(Entity entity)
		endif
        

		T item = .Item
		  = .

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		return syncedEntityOrNull



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static Unity.Entities.Entity GetCurrentAbilityEntity(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> abilities, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState> getComboState, Unity.Entities.Entity abilityGroupEntity)
		ulong local3 = 0

		System.Boolean boolean = getComboState.HasComponent(abilityGroupEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.AbilityGroupComboState item = getComboState.Item
		endif
        

		T item2 = .Item
		  = .

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		return syncedEntityOrNull



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static Unity.Entities.Entity GetNextAbilityEntity(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> abilities, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState> getComboState, Unity.Entities.Entity abilityGroupEntity)
		ulong local3 = 0

		System.Boolean boolean = getComboState.HasComponent(abilityGroupEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.AbilityGroupComboState item = getComboState.Item
		    item += 1
		    System.Int32 local7 = abilityGroupEntity.Index
		endif
        

		T item2 = .Item
		  = .

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		return syncedEntityOrNull



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static Unity.Entities.Entity GetPreviousAbilityEntity(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> abilities, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState> getComboState, Unity.Entities.Entity abilityGroupEntity)
		ulong local3 = 0

		System.Boolean boolean = getComboState.HasComponent(abilityGroupEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.AbilityGroupComboState item = getComboState.Item
		    System.Int32 local7 = abilityGroupEntity.Index
		endif
        

		T item2 = .Item
		  = .

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		return syncedEntityOrNull



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static System.Int32 Mod(System.Int32 x, System.Int32 m)
		x = m
		return x



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static System.Boolean TryGetAbilityEntity(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> abilities, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> getAbilityState, ProjectM.PrefabGUID abilityGuid, Unity.Entities.Entity& abilityEntity)
		System.Int32 local4 = abilityGuid.GuidHash
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 length = abilities.Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean boolean = .TryGetSyncedEntity(local6) //(Entity& entity)

		    if (boolean != False)

		        T item2 = .Item
		          = .

		        [instruction error - managed method being called is null]

		        if (item2 != 0)
                    goto INSN_1849475C3
                endif
		    endif
            
		    local6 += 1

		    System.Int32 length2 = abilities.Length
		endif
        
		ulong local14 = 0
		abilityEntity.Index = local14
		return local14

		INSN_1849475C3:
		abilityEntity.Index = local6



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static System.Boolean TryGetAbilityGroupStateEntity(Unity.Entities.Entity character, ProjectM.AbilityGetters& abilityGetters, ProjectM.PrefabGUID abilityGroupId, Unity.Entities.Entity& entity)
		System.Int32 local4 = abilityGroupId.GuidHash

		Unity.Entities.DynamicBuffer`1<T> item = .Item
		ulong local6 = 0
		ulong local7 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item2 = .Item
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean = .HasComponent(syncedEntityOrNull) //(Entity entity)

		        if (boolean != False)

		            T item3 = .Item
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            if (item3 != 0)
                        goto INSN_184947D48
                    endif
		        endif
                
		        local7 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local19 = 0

		    [instruction error - managed method being called is null]
		    entity.Index = length
		    ulong local20 = 0
		    return local20

		    INSN_184947D48:

		    Unity.Entities.Entity syncedEntityOrNull2 = local19.GetSyncedEntityOrNull()
		    entity.Index = syncedEntityOrNull2



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static System.Boolean TryGetAbilityGroupStateEntityWithEntityManager(Unity.Entities.Entity character, Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID abilityGroupId, Unity.Entities.Entity& entity)
		System.Int32 local4 = abilityGroupId.GuidHash

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>()
		ulong local6 = 0
		ulong local7 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean = .HasComponent<ProjectM.AbilityGroupSlot>(syncedEntityOrNull) //(Entity entity)

		        if (boolean != False)

		            ProjectM.AbilityGroupSlot componentData = .GetComponentData<ProjectM.AbilityGroupSlot>(syncedEntityOrNull) //(Entity entity)

		            [instruction error - managed method being called is null]

		            if (componentData != 0)
                        goto INSN_184947962
                    endif
		        endif
                
		        local7 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local21 = 0

		    [instruction error - managed method being called is null]
		    entity.Index = length
		    ulong local22 = 0
		    return local22

		    INSN_184947962:

		    Unity.Entities.Entity syncedEntityOrNull2 = local21.GetSyncedEntityOrNull()
		    entity.Index = syncedEntityOrNull2



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static System.Boolean TryGetAbilityGroupStateEntity(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> groupSlots, ProjectM.AbilityGetters& abilityGetters, ProjectM.PrefabGUID abilityGroupId, Unity.Entities.Entity& entity)
		System.Int32 local4 = abilityGroupId.GuidHash
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 length = groupSlots.Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean = .HasComponent(syncedEntityOrNull) //(Entity entity)

		        if (boolean != False)

		            T item2 = .Item
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            if (item2 != 0)
                        goto INSN_184947B43
                    endif
		        endif
                
		        local6 += 1

		        System.Int32 length2 = groupSlots.Length
		    endif
            
		    ulong local20 = 0

		    [instruction error - managed method being called is null]
		    entity.Index = length
		    ulong local21 = 0
		    return local21

		    INSN_184947B43:

		    Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()
		    entity.Index = syncedEntityOrNull2



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static System.Boolean TryGetAbilityGroupStateEntityWithEntityManager(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> groupSlots, Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID abilityGroupId, Unity.Entities.Entity& entity)
		System.Int32 local4 = abilityGroupId.GuidHash
		ulong local6 = 0

		System.Int32 length = groupSlots.Length

		if (length > 0)

		    ProjectM.AbilityGroupSlotBuffer item = groupSlots.Item

		    System.Boolean isSlotEntityInitialized = groupSlots.IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        Unity.Entities.Entity syncedEntityOrNull = groupSlots.GetSyncedEntityOrNull()

		        System.Boolean boolean = groupSlots.HasComponent<ProjectM.AbilityGroupSlot>(syncedEntityOrNull) //(Entity entity)

		        if (boolean != False)

		            ProjectM.AbilityGroupSlotBuffer componentData = groupSlots.GetComponentData<ProjectM.AbilityGroupSlot>(syncedEntityOrNull) //(Entity entity)
		              = componentData.

		            [instruction error - managed method being called is null]

		            if (componentData != 0)
                        goto INSN_184947777
                    endif
		        endif
                
		        local6 += 1

		        System.Int32 length2 = groupSlots.Length
		    endif
            
		    ulong local19 = 0

		    [instruction error - managed method being called is null]
		    entity.Index = length
		    ulong local20 = 0
		    return local20

		    INSN_184947777:

		    Unity.Entities.Entity syncedEntityOrNull2 = local19.GetSyncedEntityOrNull()
		    entity.Index = syncedEntityOrNull2



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static ProjectM.TryCastResultData GetAbilityCastResult(ProjectM.PrefabGUID tryCastGroupGuid, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.Entity& character, ProjectM.AbilityGetters& abilityGetters, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> abilityGroups, System.Double serverTime, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup, Unity.Physics.CollisionWorld& collisionWorld)
		ulong local9 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    ulong local12 = 0
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        T item2 = .Item
		          = .

		        T item3 = .Item
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        if (item3 != 0)
                    goto INSN_1849462ED
                endif
		    endif
            
		    local9 += 1

		    System.Int32 length2 = .Length

		    INSN_1849462ED:

		    T item4 = .Item
		      = .
		      = .
		endif
        

		[instruction error - managed method being called is null]

		if (length == 0)
            goto INSN_184946372
        endif
		ulong local20 = 0
		System.Int32 12 = 12

		ProjectM.TryCastResultData tryCastResultData = local9.Set()

		INSN_184946372:

		System.Boolean boolean = local9.HasComponent(local9) //(Entity entity)

		if (boolean == False)
            goto INSN_1849470A5
        endif

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		System.Int32 length3 = .Length

		if (length3 == 0)
            goto INSN_1849470A5
        endif

		Unity.Entities.Entity currentAbilityEntity = ProjectM.AbilityHelpers.GetCurrentAbilityEntity()
		ulong local28 = 0

		System.Boolean boolean2 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_184946478
        endif

		T item6 = .Item
		  = .
		  = .

		INSN_184946478:

		if (constant75 != 0)
            goto INSN_184946492
        endif

		if (local28 != 0)
            goto INSN_184946492
        endif

		INSN_184946492:
		  = character.

		System.Boolean boolean3 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_18494651C
        endif

		ProjectM.AbilityPriority item7 = .Item
		  = character.

		[instruction error - managed method being called is null]

		if (item7 >= item7)
            goto INSN_18494651C
        endif

		if ( > local9)
            goto INSN_18494651C
        endif

		INSN_18494651C:
		ulong local41 = 0
		ulong local42 = 0

		System.Boolean boolean4 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_184946575
        endif

		ProjectM.EnergyRequirement item8 = .Item

		INSN_184946575:
		 += 80

		System.Boolean boolean5 = .TryGetSyncedEntity(currentAbilityEntity) //(Entity& entity)

		if (boolean5 == False)
            goto INSN_1849465E4
        endif
		ulong local47 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean5 == False)
            goto INSN_1849465E4
        endif

		System.Boolean boolean6 = local47.HasComponent()

		if (boolean6 == False)
            goto INSN_1849465E4
        endif

		ProjectM.AbilityPriority item9 = local47.Item

		INSN_1849465E4:
		local47 += 68

		System.Boolean boolean7 = local47.TryGetSyncedEntity()

		if (boolean7 == False)
            goto INSN_184946671
        endif
		ulong local53 = 0

		[instruction error - managed method being called is null]
		boolean5 = boolean7

		[instruction error - managed method being called is null]

		if (boolean7 == False)
            goto INSN_184946671
        endif

		[instruction error - managed method being called is null]

		if (boolean7 != False)
            goto INSN_18494665F
        endif

		System.Boolean isPostCasting = local53.IsPostCasting(local9) //(Double serverTime)

		if (isPostCasting != False)
            goto INSN_18494666A
        endif

		if ( == local9)
            goto INSN_184946659
        endif

		if (item7 >= item9)
            goto INSN_184946671
        endif

		INSN_184946659:

		if ( > local9)
            goto INSN_184946671
        endif

		INSN_18494665F:

		INSN_18494666A:

		if ( == local9)
            goto INSN_18494665F
        endif

		INSN_184946671:

		if (local41 <= local42)
            goto INSN_1849466E1
        endif

		System.Boolean boolean8 = local53.HasComponent()

		if (boolean8 == False)
            goto INSN_1849466E1
        endif

		T item10 = local53.Item
		  = .

		if (local41 <= constant98)
            goto INSN_1849466E1
        endif

		INSN_1849466E1:

		if ( != local9)
            goto INSN_184946705
        endif
		  = .

		if (constant65 <= local42)
            goto INSN_184946705
        endif

		INSN_184946705:

		System.Boolean boolean9 = local53.HasComponent(local9) //(Entity entity)

		if (boolean9 != False)
            goto INSN_184946862
        endif

		System.Boolean boolean10 = local53.HasComponent(local9) //(Entity entity)

		if (boolean10 == False)
            goto INSN_18494677C
        endif

		T item11 = .Item

		System.Single currentCooldown = .GetCurrentCooldown(local9) //(Double serverTime)

		if (currentCooldown <= local42)
            goto INSN_18494677C
        endif

		INSN_18494677C:

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_18494687A
        endif

		T item12 = .Item
		  = .

		System.Boolean boolean11 = .TryGetSyncedEntity()

		if (boolean11 == False)
            goto INSN_184946839
        endif

		System.Boolean boolean12 = .HasComponent()

		if (boolean12 == False)
            goto INSN_184946839
        endif

		ProjectM.AbilityCooldownState item13 = .Item

		System.Single currentCooldown2 = .GetCurrentCooldown()

		if (currentCooldown2 > local42)
            goto INSN_184946857
        endif

		INSN_184946839:
		local9 += 1

		System.Int32 length5 = .Length

		INSN_184946857:

		INSN_184946862:

		ProjectM.AbilityChargesState item14 = .Item

		if (item14 == 0)
            goto INSN_184947051
        endif

		INSN_18494687A:

		System.Boolean boolean13 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean13 == False)
            goto INSN_184946DB8
        endif

		System.Boolean boolean14 = .HasComponent()

		if (boolean14 == False)
            goto INSN_184946DB8
        endif

		Unity.Entities.DynamicBuffer`1<T> item15 = .Item

		T item16 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Int32 length6 = .Length

		if (length6 <= 0)
            goto INSN_184946DB8
        endif

		T item17 = local9.Item

		if (item17 <= 1)
            goto INSN_184946A07
        endif

		if (constant133 != 2)
            goto INSN_184946D87
        endif

		INSN_184946A07:

		System.Boolean boolean15 = item17.TryGetValue()

		if (boolean15 == False)
            goto INSN_184946D87
        endif

		if ( <= local42)
            goto INSN_184946BFC
        endif

		item17..ctor()

		System.Boolean boolean16 = item17.OverlapSphere()

		Unity.Collections.NativeSortExtension.Sort<Unity.Physics.DistanceHit, ProjectM.Physics.DistanceHitDistanceComparer>()

		System.Int32 length7 = item17.Length

		if (length7 <= 0)
            goto INSN_184946BF5
        endif

		T item18 = item17.Item
		  = .

		if (constant133 == 3)
            goto INSN_184946B39
        endif

		if (constant133 != 4)
            goto INSN_184946BF2
        endif

		INSN_184946B39:

		System.Boolean boolean17 = item18.HasComponent(local9) //(Entity entity)

		if (boolean17 == False)
            goto INSN_184946BCE
        endif

		System.Boolean boolean18 = item18.HasComponent()

		if (boolean18 == False)
            goto INSN_184946BCE
        endif

		if (constant133 != 3)
            goto INSN_184946BAF
        endif

		System.Boolean isEnemies = item18.IsEnemies()

		INSN_184946BAF:

		if (constant133 != 4)
            goto INSN_184946BF2
        endif

		System.Boolean isAllies = item18.IsAllies()

		if (isAllies == False)
            goto INSN_184946BF2
        endif

		INSN_184946BCE:
		local9 += 1

		System.Int32 length8 = item18.Length

		INSN_184946BF2:

		INSN_184946BF5:

		INSN_184946BFC:
		ulong local99 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (length8 == 0)
            goto INSN_184946CB6
        endif

		if (constant133 == 3)
            goto INSN_184946C2C
        endif

		if (constant133 != 4)
            goto INSN_184946CB6
        endif

		INSN_184946C2C:
		System.Int32 640 = 640

		System.Boolean boolean19 = .HasComponent(local9) //(Entity entity)

		if (boolean19 == False)
            goto INSN_184946FE7
        endif
		System.Int32 640 = 640

		System.Boolean boolean20 = .HasComponent()

		if (boolean20 == False)
            goto INSN_184946FE7
        endif
		System.Int32 0xB48 = 2888

		if (constant133 != 3)
            goto INSN_184946C93
        endif

		System.Boolean isEnemies2 = .IsEnemies()

		INSN_184946C93:

		if (constant133 != 4)
            goto INSN_184946CB6
        endif

		System.Boolean isAllies2 = .IsAllies()

		if (isAllies2 != False)
            goto INSN_184946FE7
        endif

		INSN_184946CB6:
		System.Int32 672 = 672

		System.Boolean boolean21 = .CheckConditionGroup()

		if (boolean21 == False)
            goto INSN_184946FE7
        endif
		ulong local108 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean21 != False)
            goto INSN_184946FE7
        endif
		System.Int32 464 = 464

		System.Boolean boolean22 = .HasComponent()

		if (boolean22 == False)
            goto INSN_184946D4C
        endif
		System.Int32 496 = 496

		System.Boolean boolean23 = .HasComponent(local9) //(Entity entity)

		if (boolean23 == False)
            goto INSN_184946FE7
        endif

		INSN_184946D4C:

		.set_Item()

		INSN_184946D87:

		System.Int32 length9 = .Length

		INSN_184946DB8:
		System.Int32 600 = 600

		System.Boolean boolean24 = .HasComponent(local9) //(Entity entity)

		if (boolean24 == False)
            goto INSN_184946E95
        endif

		Unity.Entities.DynamicBuffer`1<T> item19 = .Item

		System.Int32 length10 = .Length

		if (length10 <= 0)
            goto INSN_184946E8E
        endif

		T item20 = .Item
		  = .
		System.Int32 672 = 672

		System.Boolean boolean25 = .CheckConditionGroup()

		if (boolean25 == False)
            goto INSN_18494703C
        endif
		local9 += 1

		System.Int32 length11 = .Length

		INSN_184946E8E:
		System.Int32 600 = 600

		INSN_184946E95:

		System.Boolean boolean26 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean26 == False)
            goto INSN_184946F5E
        endif

		Unity.Entities.DynamicBuffer`1<T> item21 = .Item

		System.Int32 length12 = .Length

		if (length12 <= 0)
            goto INSN_184946F5E
        endif

		T item22 = .Item
		  = .
		System.Int32 672 = 672

		System.Boolean boolean27 = .CheckConditionGroup()

		if (boolean27 == False)
            goto INSN_18494703C
        endif
		local9 += 1

		System.Int32 length13 = .Length

		INSN_184946F5E:
		ulong local127 = 0

		ProjectM.TryCastResultData tryCastResultData2 = .Set()
		  = tryCastResultData2.
		return constant133

		INSN_184946FE7:
		ulong local131 = 0
		System.Int32 8 = 8

		ProjectM.TryCastResultData tryCastResultData3 = .Set()
		  = tryCastResultData3.

		INSN_18494703C:

		INSN_184947051:
		ulong local137 = 0

		ProjectM.TryCastResultData tryCastResultData4 = .Set()
		  = tryCastResultData4.

		INSN_1849470A5:
		ulong local141 = 0

		ProjectM.TryCastResultData tryCastResultData5 = .Set()
		  = tryCastResultData5.



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static ProjectM.TryCastResultData GetAbilityCastResult(ProjectM.PrefabGUID tryCastGroupGuid, ProjectM.AbilityBar_Shared& abilityBarShared, ProjectM.AbilityBar_Client& abilityBarClient, Unity.Entities.Entity& character, ProjectM.AbilityGetters& abilityGetters, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> abilityGroups, System.Double serverTime, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup, Unity.Physics.CollisionWorld& collisionWorld)
		ulong local10 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    ulong local13 = 0
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        T item2 = .Item
		          = .

		        System.Boolean boolean = .TryGetSyncedEntity(local13) //(Entity& entity)

		        if (boolean != False)

		            System.Boolean boolean2 = .HasComponent(local13) //(Entity entity)

		            if (boolean2 != False)

		                ProjectM.AbilityGroupSlot item3 = .Item

		                [instruction error - managed method being called is null]

		                if (item3 != 0)
                            goto INSN_184945CC7
                        endif
		            endif
                    
		            local10 += 1

		            System.Int32 length2 = .Length
		        endif
                

		        [instruction error - managed method being called is null]

		        if (length != 0)
                    goto INSN_184945F31
                endif
		        local10 += 76

		        System.Boolean boolean3 = local10.TryGetSyncedEntity(local10) //(Entity& entity)

		        if (boolean3 != False)
                    goto INSN_184945D16
                endif

		        System.Boolean boolean4 = local10.HasComponent(local10) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_184945F22
                endif

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		        System.Int32 length3 = .Length

		        if (length3 == 0)
                    goto INSN_184945F22
                endif

		        Unity.Entities.Entity currentAbilityEntity = ProjectM.AbilityHelpers.GetCurrentAbilityEntity()

		        System.Boolean boolean5 = .HasComponent(currentAbilityEntity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_184945C28
                endif

		        T item5 = .Item

		        INSN_184945C28:
		        //UNKNOWN CLASS OFFSET READ HERE
		         += 240

		        System.Boolean boolean6 = .HasComponent(currentAbilityEntity) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_184945D8D
                endif

		        ProjectM.AbilityPriority item6 = .Item
		        ulong local38 = 0
		          = currentAbilityEntity.

		        [instruction error - managed method being called is null]

		        if (item6 >= item6)
                    goto INSN_184945D94
                endif

		        if (local10 != 0)
                    goto INSN_184945D94
                endif
		        System.Int32 9 = 9

		        INSN_184945CC7:

		        T item7 = .Item
		          = .
		          = .

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        INSN_184945D16:
		        ulong local42 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (syncedEntityOrNull == 0)
                    goto INSN_184945B54
                endif

		        [instruction error - managed method being called is null]

		        if (syncedEntityOrNull == 0)
                    goto INSN_184945B54
                endif
		        ulong local46 = 0

		        ProjectM.TryCastResultData tryCastResultData = currentAbilityEntity.Set()

		        INSN_184945D8D:

		        INSN_184945D94:

		        System.Boolean boolean7 = currentAbilityEntity.TryGetSyncedEntity(syncedEntityOrNull) //(Entity& entity)

		        if (boolean7 == False)
                    goto INSN_184945E07
                endif
		        ulong local50 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean7 == False)
                    goto INSN_184945E00
                endif

		        System.Boolean boolean8 = currentAbilityEntity.HasComponent()

		        if (boolean8 == False)
                    goto INSN_184945E00
                endif

		        ProjectM.AbilityPriority item8 = currentAbilityEntity.Item

		        INSN_184945E00:

		        INSN_184945E07:

		        System.Boolean isPostCasting = currentAbilityEntity.IsPostCasting(boolean7) //(Double serverTime)

		        if (isPostCasting != False)
                    goto INSN_184945EAE
                endif

		        if (item6 >= item8)
                    goto INSN_184945EB5
                endif
		        ulong local56 = 0
		        System.Int32 5 = 5

		        ProjectM.TryCastResultData tryCastResultData2 = currentAbilityEntity.Set()
		        ProjectM.TryCastResult result = tryCastResultData2.Result
		          = tryCastResultData2.
		        tryCastGroupGuid.GuidHash = constant68
		        tryCastGroupGuid. = result
		        tryCastGroupGuid. = tryCastResultData2
		        return tryCastGroupGuid

		        INSN_184945EAE:

		        if ( == local10)
                    goto INSN_184945E3F
                endif

		        INSN_184945EB5:

		        ProjectM.TryCastResultData abilityCastResult = ProjectM.AbilityHelpers.GetAbilityCastResult()

		        INSN_184945F22:

		        INSN_184945F31:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static System.Boolean TryGetGroupSlotIndexFromInputFlag(ProjectM.InputFlag inputFlag, System.Int32& groupSlotIndex)
		groupSlotIndex.m_value = 0xFFFFFFFF

		if (inputFlag <= constant2)

		    if (inputFlag <= constant3)

		        if (inputFlag <= constant4)

		            if (inputFlag <= constant5)

		                if (inputFlag <= constant6)

		                    if (inputFlag <= constant7)

		                        if (inputFlag <= constant8)

		                            if (inputFlag <= constant9)

		                                if (inputFlag > constant10)
		                                    ulong local2 = 0
		                                    groupSlotIndex.m_value = local2
		                                    System.Boolean local3 = local2 != -1
		                                    return local3
		                                endif
                                        
		                                groupSlotIndex.m_value = 1
		                                System.Boolean local4 = 1 != 0xFFFFFFFFFFFFFFFF
		                                return local4
		                            endif
                                    
		                            groupSlotIndex.m_value = 2
		                            System.Boolean local5 = 2 != 0xFFFFFFFFFFFFFFFF
		                            return local5
		                        endif
                                
		                        groupSlotIndex.m_value = 3
		                        System.Boolean local6 = 3 != 0xFFFFFFFFFFFFFFFF
		                        return local6
		                    endif
                            
		                    groupSlotIndex.m_value = 4
		                    System.Boolean local7 = 4 != 0xFFFFFFFFFFFFFFFF
		                    return local7
		                endif
                        
		                groupSlotIndex.m_value = 5
		                System.Boolean local8 = 5 != 0xFFFFFFFFFFFFFFFF
		                return local8
		            endif
                    
		            groupSlotIndex.m_value = 6
		            System.Boolean local9 = 6 != 0xFFFFFFFFFFFFFFFF
		            return local9
		        endif
                
		        groupSlotIndex.m_value = 7
		        System.Boolean local10 = 7 != 0xFFFFFFFFFFFFFFFF
		        return local10
		    endif
            
		    groupSlotIndex.m_value = 8
		endif
        
		System.Boolean local11 = 0xFFFFFFFF != 0xFFFFFFFFFFFFFFFF
		return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityHelpers
	static System.Boolean TryGetInputFlagFromGroupSlotIndex(System.Int32 groupSlotIndex, ProjectM.InputFlag& inputFlag)

		if (groupSlotIndex <= 8)
		    groupSlotIndex += constant2
		    System.Int64 local2 = 2
		    inputFlag.value__ = local2
		    System.Boolean local3 = local2 != 0
		    return local3
		    System.Int64 local4 = 4
		    inputFlag.value__ = local4
		    System.Boolean local5 = local4 != 0
		    return local5
		    System.Int64 local6 = 8
		    inputFlag.value__ = local6
		    System.Boolean local7 = local6 != 0
		    return local7
		    System.Int64 local8 = 16
		    inputFlag.value__ = local8
		    System.Boolean local9 = local8 != 0
		    return local9
		    System.Int64 local10 = 32
		    inputFlag.value__ = local10
		    System.Boolean local11 = local10 != 0
		    return local11
		    System.Int64 local12 = 64
		    inputFlag.value__ = local12
		    System.Boolean local13 = local12 != 0
		    return local13
		    System.Int64 local14 = 128
		    inputFlag.value__ = local14
		    System.Boolean local15 = local14 != 0
		    return local15
		    System.Int64 local16 = 256
		    inputFlag.value__ = local16
		    System.Boolean local17 = local16 != 0
		    return local17
		    System.Int64 local18 = 512
		    inputFlag.value__ = local18
		    System.Boolean local19 = local18 != 0
		    return local19
		endif
        
		ulong local20 = 0
		inputFlag.value__ = local20
		System.Boolean local21 = local20 != 0
		return local21

		if (local20 > 0)

		    if (local20 <= 0)
                goto INSN_184947E7F
            endif

		    if (local20 <= 0)
                goto INSN_184947E83
            endif

		    if (local20 <= 0)
                goto INSN_184947E87
            endif

		    if (local20 <= 0)
                goto INSN_184947E8B
            endif

		    if (local20 <= 0)
                goto INSN_184947E8F
            endif

		    if (local20 <= 0)
                goto INSN_184947E93
            endif

		    if (local20 <= 0)
                goto INSN_184947E97
            endif

		    if (local20 <= 0)
                goto INSN_184947E9B
            endif


