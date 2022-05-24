Type: HasAggroTargetMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HasAggroTargetMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.HasAggroTarget>()
		return behaviourTreeResult


