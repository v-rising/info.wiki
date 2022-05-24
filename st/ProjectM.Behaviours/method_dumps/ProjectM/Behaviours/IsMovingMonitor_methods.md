Type: IsMovingMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsMovingMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.IsMoving>()
		return behaviourTreeResult


