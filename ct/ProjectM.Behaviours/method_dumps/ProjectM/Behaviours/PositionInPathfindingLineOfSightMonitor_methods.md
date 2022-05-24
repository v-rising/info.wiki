Type: PositionInPathfindingLineOfSightMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.PositionInPathfindingLineOfSight>()
		return behaviourTreeResult


