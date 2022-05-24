Type: LookAlongRotation


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAlongRotation
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.LookShared.Initialize(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return behaviourTreeResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAlongRotation
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .

		Unity.Mathematics.quaternion quaternion = .ReadFromBlackboard<Unity.Mathematics.quaternion>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.LookShared.LookAtPosition()
		return behaviourTreeResult


