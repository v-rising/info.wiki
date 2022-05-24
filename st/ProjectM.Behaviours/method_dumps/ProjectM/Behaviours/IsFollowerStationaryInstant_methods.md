Type: IsFollowerStationaryInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsFollowerStationaryInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.IsFollowerStationary>()
		return behaviourTreeResult


