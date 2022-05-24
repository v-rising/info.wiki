Type: EntityInLineOfSightMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSightMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.EntityInLineOfSight>()
		return behaviourTreeResult


