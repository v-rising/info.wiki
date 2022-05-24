Type: Int_EqualsMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_EqualsMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.Int_Equals>()
		return behaviourTreeResult


