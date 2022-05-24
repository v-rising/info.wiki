Type: Float_LessThan


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_LessThan
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<System.Single> register = this.Register

		System.Single single = context.ReadFromBlackboard<System.Single>(register) //(SharedField`1 register)
		return 


