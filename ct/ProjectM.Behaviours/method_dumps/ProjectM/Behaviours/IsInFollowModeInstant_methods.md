Type: IsInFollowModeInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInFollowModeInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.IsInFollowMode>()
		return behaviourTreeResult


