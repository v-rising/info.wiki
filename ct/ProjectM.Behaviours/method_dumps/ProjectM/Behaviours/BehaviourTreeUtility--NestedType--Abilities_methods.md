Type: Abilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility/Abilities
	static System.Boolean TryGetAbilityStateBuffer(System.Int32 abilityIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>& result)
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer = jobData.GetAbilityGroupSlotBuffer
		ulong local6 = 0
		  = jobData.
		Unity.Entities.LookupCache m_Cache = jobData.GetAbilityGroupSlot.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = jobData.GetAbilityGroupSlot

		System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(local6) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item
		        result.m_Buffer = constant15
		    else
		        ulong local13 = 0
		        result.m_Buffer = local13
		        result. = local13
		    endif
            
		    return local13


