Type: Bool_IsTrueMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrueMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.Bool_IsTrue>()
		return behaviourTreeResult


