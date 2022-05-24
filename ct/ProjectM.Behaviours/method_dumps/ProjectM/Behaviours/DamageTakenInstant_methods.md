Type: DamageTakenInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTakenInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.DamageTaken>()
		return behaviourTreeResult


