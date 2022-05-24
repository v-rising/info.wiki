Type: Float_LessThanMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_LessThanMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.Float_LessThan>()
		return behaviourTreeResult


