Type: Int_LessThanInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_LessThanInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.Int_LessThan>()
		return behaviourTreeResult


