Type: CopyEntityReference


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CopyEntityReference
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		    ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> outRegister = this.OutRegister

		    context.WriteToBlackboard<Unity.Entities.Entity>(outRegister, entity) //(SharedField`1 register, T value)
		else
		endif
        
		return 1


