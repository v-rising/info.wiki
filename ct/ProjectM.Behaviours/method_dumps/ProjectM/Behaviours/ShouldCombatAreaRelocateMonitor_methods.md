Type: ShouldCombatAreaRelocateMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldCombatAreaRelocateMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.ShouldCombatAreaRelocate>()
		return behaviourTreeResult


