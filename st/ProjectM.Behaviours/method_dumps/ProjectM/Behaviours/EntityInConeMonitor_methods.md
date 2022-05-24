Type: EntityInConeMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInConeMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.EntityInCone>()
		return behaviourTreeResult


