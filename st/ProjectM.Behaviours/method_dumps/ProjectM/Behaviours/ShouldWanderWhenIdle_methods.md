Type: ShouldWanderWhenIdle


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldWanderWhenIdle
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject

		ProjectM.MiscAiGameplayData item = .Item
		System.Boolean local5 = item == 0
		return local5


