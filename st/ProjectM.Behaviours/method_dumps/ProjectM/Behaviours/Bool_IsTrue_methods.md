Type: Bool_IsTrue


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrue
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Boolean boolean = context.ReadFromBlackboard<System.Boolean>()
		return boolean


