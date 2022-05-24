Type: Bool_IsTrueInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrueInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.Bool_IsTrue>()
		return behaviourTreeResult


