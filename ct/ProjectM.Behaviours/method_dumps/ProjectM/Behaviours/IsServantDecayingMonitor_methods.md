Type: IsServantDecayingMonitor


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsServantDecayingMonitor
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Monitor<ProjectM.Behaviours.IsServantDecaying>()
		return behaviourTreeResult


