Type: TimePassedSinceBlackboardInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboardInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.TimePassedSinceBlackboard>()
		return behaviourTreeResult


