Type: Int_GreaterThanInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThanInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.Int_GreaterThan>()
		return behaviourTreeResult


