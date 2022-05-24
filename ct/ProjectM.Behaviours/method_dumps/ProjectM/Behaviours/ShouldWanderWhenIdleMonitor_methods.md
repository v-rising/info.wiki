Type: ShouldWanderWhenIdleMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldWanderWhenIdleMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.ShouldWanderWhenIdle>()
		return behaviourTreeResult


