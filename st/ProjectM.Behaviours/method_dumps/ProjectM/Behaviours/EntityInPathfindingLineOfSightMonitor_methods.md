Type: EntityInPathfindingLineOfSightMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.EntityInPathfindingLineOfSight>()
		return behaviourTreeResult


