Type: TrySetEntityToFollowTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToFollowTarget
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]

		        context.WriteToBlackboard<Unity.Entities.Entity>()
		    else
		    endif
            
		    return 1


