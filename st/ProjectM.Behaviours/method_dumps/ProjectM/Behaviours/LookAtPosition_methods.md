Type: LookAtPosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtPosition
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.LookShared.Initialize(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return behaviourTreeResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtPosition
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.LookShared.LookAtPosition()
		return behaviourTreeResult


