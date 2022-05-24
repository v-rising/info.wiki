Type: TrySetEntityToPrisonCell


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrisonCell
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity subject2 = context.Subject

		    ProjectM.Imprisoned item = .Item
		    ulong local7 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        context.WriteToBlackboard<Unity.Entities.Entity>()
		        ulong local9 = 0
		        return local9
		    endif
            
		    return 1


