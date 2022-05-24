Type: ResetAllCooldowns


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ResetAllCooldowns
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		System.Int32 length = .Length
		ulong local8 = 0

		if (length > 0)

		    System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility/Abilities.TryGetAbilityStateBuffer(local8, context, jobData, local4) //(Int32 abilityIndex, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData, DynamicBuffer`1& result)

		    if (boolean != False)

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            T item2 = .Item
		              = .

		            T item3 = .Item

		            .SetCooldown()

		            .set_Item()
		            local8 += 1

		            System.Int32 length3 = .Length
		        endif
                
		        local8 += 1
		    endif
            
		    ulong local17 = 0
		    return local17


