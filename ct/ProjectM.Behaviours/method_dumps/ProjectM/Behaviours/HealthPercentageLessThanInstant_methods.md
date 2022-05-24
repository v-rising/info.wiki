Type: HealthPercentageLessThanInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HealthPercentageLessThanInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.HealthPercentageLessThan>()
		return behaviourTreeResult


