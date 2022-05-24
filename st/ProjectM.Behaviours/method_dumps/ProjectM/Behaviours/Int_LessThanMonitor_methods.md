Type: Int_LessThanMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_LessThanMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.Int_LessThan>()
		return behaviourTreeResult


