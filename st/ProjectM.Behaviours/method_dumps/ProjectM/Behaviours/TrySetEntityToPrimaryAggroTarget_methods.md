Type: TrySetEntityToPrimaryAggroTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAggroTarget
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    context.WriteToBlackboard<Unity.Entities.Entity>()
		else
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    context.WriteToBlackboard<Unity.Entities.Entity>()
		endif
        
		return 1


