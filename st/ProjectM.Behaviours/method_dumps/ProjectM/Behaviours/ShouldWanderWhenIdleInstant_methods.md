Type: ShouldWanderWhenIdleInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldWanderWhenIdleInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.ShouldWanderWhenIdle>()
		return behaviourTreeResult


