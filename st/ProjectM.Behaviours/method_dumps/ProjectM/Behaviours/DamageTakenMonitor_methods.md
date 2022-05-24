Type: DamageTakenMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTakenMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.DamageTaken>()
		return behaviourTreeResult


