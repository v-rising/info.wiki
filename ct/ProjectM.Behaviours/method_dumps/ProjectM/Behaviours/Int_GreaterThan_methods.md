Type: Int_GreaterThan


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThan
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<System.Int32> register = this.Register

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>(register) //(SharedField`1 register)
		System.Boolean local5 = int32 > constant5
		return local5


