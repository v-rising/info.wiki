Type: HasAggroTargetInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HasAggroTargetInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.HasAggroTarget>()
		return behaviourTreeResult


