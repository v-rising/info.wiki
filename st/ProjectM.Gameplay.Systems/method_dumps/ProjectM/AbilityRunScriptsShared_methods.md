Type: AbilityRunScriptsShared


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsShared
	static System.Int32 GetSlotIndex(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity character, Unity.Entities.Entity abilityGroup)
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupSlotBuffer>()
		ulong local5 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean boolean = .HasComponent<ProjectM.AbilityGroupSlot>()

		    if (boolean != False)

		        ProjectM.AbilityGroupSlot componentData = .GetComponentData<ProjectM.AbilityGroupSlot>()
		        Unity.Entities.Entity _Entity = componentData.StateEntity._Entity

		        [instruction error - managed method being called is null]

		        if (componentData != 0)
                    goto INSN_181224796
                endif
		    endif
            
		    local5 += 1

		    System.Int32 length2 = .Length
		endif
        
		return -1

		INSN_181224796:


