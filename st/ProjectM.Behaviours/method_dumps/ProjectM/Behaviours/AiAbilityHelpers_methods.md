Type: AiAbilityHelpers


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Boolean TryGetAbilityGroupStateEntity(System.Int32 abilityIndex, Unity.Entities.Entity entity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer, Unity.Entities.Entity& result)
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		System.Int32 length = .Length

		if (abilityIndex < length)

		    T item2 = .Item
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        T item3 = .Item
		          = .

		        System.Boolean boolean = getAbilityGroupSlot.HasComponent()

		        if (boolean != False)

		            T item4 = .Item
		              = .
		        else
		            ulong local18 = 0
		        endif
                
		        return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Boolean TryGetAbilityStateBuffer(System.Int32 abilityIndex, Unity.Entities.Entity entity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer> getAbilityStateBuffer, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>& result)
		ulong local6 = 0
		Unity.Entities.LookupCache m_Cache = getAbilityGroupSlot.m_Cache

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean != False)

		    System.Boolean boolean2 = getAbilityStateBuffer.HasComponent(local6) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item
		    else
		        ulong local14 = 0
		    endif
            
		    return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Boolean TryGetPreviousAbilityStateEntity(System.Int32 abilityIndex, Unity.Entities.Entity entity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState> getAbilityGroupComboState, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer> getAbilityStateBuffer, Unity.Entities.Entity& result)
		ulong local7 = 0

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean != False)
		      = boolean.

		    System.Boolean boolean2 = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		    if (boolean2 != False)

		        System.Boolean boolean3 = abilityIndex.HasComponent(entity) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.DynamicBuffer`1<T> item = abilityIndex.Item

		            Unity.Entities.Entity previousAbilityEntity = ProjectM.AbilityHelpers.GetPreviousAbilityEntity()
		            abilityIndex.m_value = previousAbilityEntity
		        else
		            ulong local17 = 0
		            boolean.m_value = local17
		            ulong local18 = 0
		        endif
                
		        return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Boolean IsAbilityOnCooldown(System.Int32 abilityIndex, Unity.Entities.Entity entity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState> getAbilityCooldownState, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer> getAbilityStateBuffer, System.Double elapsedTime)
		ulong local7 = 0
		ulong local8 = 0
		  = local7.
		  = local7.

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean != False)

		    System.Boolean boolean2 = abilityIndex.HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length

		        if (length > 0)
		            ulong local16 = 0

		            T item2 = .Item
		              = .

		            System.Boolean boolean3 = .TryGetSyncedEntity()

		            if (boolean3 != False)

		                System.Boolean boolean4 = getAbilityCooldownState.HasComponent()

		                if (boolean4 != False)

		                    ProjectM.AbilityCooldownState item3 = .Item

		                    System.Single currentCooldown = .GetCurrentCooldown()

		                    if (currentCooldown > local16)
                                goto INSN_180EA251A
                            endif
		                endif
                        
		                local8 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		        else
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Void SetAbilityCooldown(System.Int32 abilityIndex, Unity.Entities.Entity entity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot, Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState> getAbilityCooldownState, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer, Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer> getAbilityStateBuffer, System.Single cooldown, System.Double elapsedTime)
		ulong local8 = 0
		ulong local9 = 0
		  = local8.
		  = local8.

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean != False)

		    System.Boolean boolean2 = abilityIndex.HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length

		        if (length > 0)

		            T item2 = .Item
		              = .

		            System.Boolean boolean3 = .TryGetSyncedEntity()

		            if (boolean3 != False)

		                System.Boolean boolean4 = getAbilityCooldownState.HasComponent()

		                if (boolean4 != False)

		                    ProjectM.AbilityCooldownState item3 = .Item

		                    .SetCooldown()

		                    getAbilityCooldownState.set_Item()
		                endif
                        
		                local9 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Boolean TryGetAbilityGroupStateEntity(Unity.Entities.EntityManager entityManager, System.Int32 abilityIndex, Unity.Entities.Entity entity, Unity.Entities.Entity& result)

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		System.Int32 length = .Length

		if (abilityIndex < length)

		    T item = .Item
		    ulong local8 = 0
		      = .

		    System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		    if (isSlotEntityInitialized != False)

		        T item2 = .Item
		          = .

		        System.Boolean boolean = .HasComponent<ProjectM.AbilityGroupSlot>(entity) //(Entity entity)

		        if (boolean != False)

		            ProjectM.AbilityGroupSlot componentData = .GetComponentData<ProjectM.AbilityGroupSlot>(entity) //(Entity entity)
		            Unity.Entities.Entity _Entity = componentData.StateEntity._Entity
		            result.Index = _Entity
		        else
		            ulong local14 = 0
		            result.Index = local14
		        endif
                
		        return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Boolean TryGetAbilityStateBuffer(Unity.Entities.EntityManager entityManager, System.Int32 abilityIndex, Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>& result)
		ulong local4 = 0

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.AbilityStateBuffer>(local4) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer = .GetBuffer<ProjectM.AbilityStateBuffer>()
		        result.m_Buffer = constant14
		        return True
		    endif
            
		    ulong local8 = 0
		    result.m_Buffer = local8
		    result. = local8
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Boolean TryGetCurrentAbilityStateEntity(Unity.Entities.EntityManager entityManager, System.Int32 abilityIndex, Unity.Entities.Entity entity, Unity.Entities.Entity& result)
		. = 0

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity(entityManager, abilityIndex, entity, result) //(EntityManager entityManager, Int32 abilityIndex, Entity entity, Entity& result)

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityStateBuffer()

		    if (boolean2 != False)

		        Unity.Entities.Entity currentAbilityEntity = ProjectM.AbilityHelpers.GetCurrentAbilityEntity()
		        result.Index = currentAbilityEntity
		    else
		        ulong local11 = 0
		        result.Index = local11
		    endif
            
		    return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Boolean IsAbilityOnCooldown(Unity.Entities.EntityManager entityManager, System.Int32 abilityIndex, Unity.Entities.Entity entity, System.Double elapsedTime)
		ulong local5 = 0

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityStateBuffer()

		if (boolean != False)

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local8 = 0

		        T item = .Item
		          = .

		        System.Boolean boolean2 = .TryGetSyncedEntity()

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent<ProjectM.AbilityCooldownState>()

		            if (boolean3 != False)

		                ProjectM.AbilityCooldownState componentData = .GetComponentData<ProjectM.AbilityCooldownState>()

		                System.Single currentCooldown = .GetCurrentCooldown(elapsedTime) //(Double serverTime)

		                if (currentCooldown > local8)
                            goto INSN_180EA22A3
                        endif
		            endif
                    
		            local5 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    else
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AiAbilityHelpers
	static System.Void SetAbilityCooldown(Unity.Entities.EntityManager entityManager, System.Int32 abilityIndex, Unity.Entities.Entity entity, System.Single cooldown, System.Double elapsedTime)
		ulong local6 = 0

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityStateBuffer()

		if (boolean != False)

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        System.Boolean boolean2 = .TryGetSyncedEntity()

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent<ProjectM.AbilityCooldownState>()

		            if (boolean3 != False)

		                ProjectM.AbilityCooldownState componentData = .GetComponentData<ProjectM.AbilityCooldownState>()

		                .SetCooldown()

		                .SetComponentData<ProjectM.AbilityCooldownState>()
		            endif
                    
		            local6 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        return


