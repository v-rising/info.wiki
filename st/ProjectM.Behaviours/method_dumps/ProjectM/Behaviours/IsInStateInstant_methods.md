Type: IsInStateInstant


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInStateInstant
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject

		ProjectM.Behaviours.BehaviourTreeState item = .Item
		System.Boolean local6 = item != constant7
		return local6


