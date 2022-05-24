Type: EntityInConeInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInConeInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.EntityInCone>()
		return behaviourTreeResult


