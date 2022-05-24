Type: HasAlertTargetInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HasAlertTargetInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.HasAlertTarget>()
		return behaviourTreeResult


