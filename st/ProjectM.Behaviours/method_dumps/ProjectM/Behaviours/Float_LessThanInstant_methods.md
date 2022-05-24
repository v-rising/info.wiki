Type: Float_LessThanInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_LessThanInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.Float_LessThan>()
		return behaviourTreeResult


