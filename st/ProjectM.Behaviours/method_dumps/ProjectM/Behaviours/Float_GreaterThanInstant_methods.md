Type: Float_GreaterThanInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_GreaterThanInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.Float_GreaterThan>()
		return behaviourTreeResult


