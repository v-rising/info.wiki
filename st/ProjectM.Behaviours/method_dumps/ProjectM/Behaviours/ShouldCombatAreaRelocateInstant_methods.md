Type: ShouldCombatAreaRelocateInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldCombatAreaRelocateInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.ShouldCombatAreaRelocate>()
		return behaviourTreeResult


