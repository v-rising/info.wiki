Type: DelayUntilDamageTakenConstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenConstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.DelayUntilDamageTakenShared.Initialize()
		return behaviourTreeResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenConstant
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<System.Single> healthThresholdRegister = this.HealthThresholdRegister

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.DelayUntilDamageTakenShared.CheckIfBelowThreshold(context, jobData, healthThresholdRegister) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData, PrivateField`1 healthThresholdRegister)
		return behaviourTreeResult


