Type: TimePassedSinceBlackboardMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboardMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.TimePassedSinceBlackboard>()
		return behaviourTreeResult


