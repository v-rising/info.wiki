Type: DelayUntilDamageTakenShared


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenShared
	static ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, System.Single healthLossThreshold, ProjectM.Behaviours.PrivateField`1<System.Single> healthThresholdRegister)
		System.Int32 local4 = healthThresholdRegister.BlackboardIndex

		T item = .Item

		context.WriteToBlackboard<System.Single>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.DelayUntilDamageTakenShared.CheckIfBelowThreshold()
		return behaviourTreeResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DelayUntilDamageTakenShared
	static ProjectM.Behaviours.BehaviourTreeResult CheckIfBelowThreshold(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, ProjectM.Behaviours.PrivateField`1<System.Single> healthThresholdRegister)
		System.Int32 local3 = healthThresholdRegister.BlackboardIndex

		T item = .Item

		System.Single single = context.ReadFromBlackboard<System.Single>()
		return 2


