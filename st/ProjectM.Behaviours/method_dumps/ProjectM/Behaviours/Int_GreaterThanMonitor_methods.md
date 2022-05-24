Type: Int_GreaterThanMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThanMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.Int_GreaterThan>()
		return behaviourTreeResult


