Type: LookAtEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtEntity
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.LookShared.Initialize(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return behaviourTreeResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtEntity
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> register = this.Register

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(register) //(SharedField`1 register)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.LookShared.LookAtPosition()
		else
		endif
        
		return 1


