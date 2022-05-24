Type: TimePassedSinceInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.ConditionEvaluator.Instant<ProjectM.Behaviours.TimePassedSince>()
		return behaviourTreeResult


