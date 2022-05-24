Type: SetMoveSpeed


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetMoveSpeed
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0

		T item = .Item
		  = .

		System.Single single = .Get()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.SetMoveSpeedShared.SetMoveSpeed(single, context, jobData) //(Single speed, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return behaviourTreeResult


