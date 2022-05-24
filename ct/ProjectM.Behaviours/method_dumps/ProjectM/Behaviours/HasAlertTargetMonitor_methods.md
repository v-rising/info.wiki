Type: HasAlertTargetMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HasAlertTargetMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.HasAlertTarget>()
		return behaviourTreeResult


