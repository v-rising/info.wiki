Type: DelayUntilDamageTaken


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTaken
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Single single = context.ReadFromBlackboard<System.Single>()
		ProjectM.Behaviours.PrivateField`1<System.Single> healthThresholdRegister = this.HealthThresholdRegister

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.DelayUntilDamageTakenShared.Initialize(context, jobData, single, healthThresholdRegister) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData, Single healthLossThreshold, PrivateField`1 healthThresholdRegister)
		return behaviourTreeResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTaken
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<System.Single> healthThresholdRegister = this.HealthThresholdRegister

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.DelayUntilDamageTakenShared.CheckIfBelowThreshold(context, jobData, healthThresholdRegister) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData, PrivateField`1 healthThresholdRegister)
		return behaviourTreeResult


