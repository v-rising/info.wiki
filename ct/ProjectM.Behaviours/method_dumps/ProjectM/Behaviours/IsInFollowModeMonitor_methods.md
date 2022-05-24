Type: IsInFollowModeMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInFollowModeMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.IsInFollowMode>()
		return behaviourTreeResult


