Type: MapCollisionRadiusToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.MapCollisionRadiusToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    T item = .Item

		    context.WriteToBlackboard<System.Single>()
		    ulong local7 = 0
		    return local7
		endif
        
		return 1


