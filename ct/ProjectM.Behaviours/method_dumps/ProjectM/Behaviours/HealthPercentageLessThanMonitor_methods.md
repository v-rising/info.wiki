Type: HealthPercentageLessThanMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HealthPercentageLessThanMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.HealthPercentageLessThan>()
		return behaviourTreeResult


