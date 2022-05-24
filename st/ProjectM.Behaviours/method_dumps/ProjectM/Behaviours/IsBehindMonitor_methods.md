Type: IsBehindMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBehindMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.IsBehind>()
		return behaviourTreeResult


