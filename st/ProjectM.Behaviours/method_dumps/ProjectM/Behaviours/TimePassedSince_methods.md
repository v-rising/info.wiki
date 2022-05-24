Type: TimePassedSince


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSince
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<System.Double> register = this.Register

		System.Double double = context.ReadFromBlackboard<System.Double>(register) //(SharedField`1 register)
		return 


