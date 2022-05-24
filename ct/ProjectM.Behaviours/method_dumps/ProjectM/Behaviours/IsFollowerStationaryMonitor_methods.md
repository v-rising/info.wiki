Type: IsFollowerStationaryMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsFollowerStationaryMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.IsFollowerStationary>()
		return behaviourTreeResult


