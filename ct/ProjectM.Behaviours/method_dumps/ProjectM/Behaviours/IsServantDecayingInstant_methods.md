Type: IsServantDecayingInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsServantDecayingInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.IsServantDecaying>()
		return behaviourTreeResult


