Type: IsBlackboardEntityNullInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBlackboardEntityNullInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.IsBlackboardEntityNull>()
		return behaviourTreeResult


