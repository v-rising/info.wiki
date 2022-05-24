Type: EntityPositionToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityPositionToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    context.WriteToBlackboard<Unity.Mathematics.float3>()
		else
		endif
        
		return 1


