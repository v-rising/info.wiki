Type: PositionInLineOfSightMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PositionInLineOfSightMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.PositionInLineOfSight>()
		return behaviourTreeResult


