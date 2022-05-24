Type: TimePassedSinceMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.TimePassedSince>()
		return behaviourTreeResult


