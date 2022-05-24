Type: EntityMoveSpeedToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityMoveSpeedToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ProjectM.Behaviours.SharedField`1<System.Single> outRegister = this.OutRegister

		    [instruction error - managed method being called is null]
		    System.Int32 local8 = outRegister.BlackboardIndex

		    context.WriteToBlackboard<System.Single>()
		else
		endif
        
		return 1


