Type: IsBlackboardEntityNullMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBlackboardEntityNullMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.IsBlackboardEntityNull>()
		return behaviourTreeResult


