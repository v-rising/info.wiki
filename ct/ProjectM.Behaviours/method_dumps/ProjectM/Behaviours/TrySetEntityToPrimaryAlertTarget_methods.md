Type: TrySetEntityToPrimaryAlertTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAlertTarget
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    context.WriteToBlackboard<Unity.Entities.Entity>()
		else
		endif
        
		return 1


