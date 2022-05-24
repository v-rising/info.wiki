Type: Float_GreaterThanMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_GreaterThanMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.Float_GreaterThan>()
		return behaviourTreeResult


