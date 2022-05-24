Type: Float_Subtract


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_Subtract
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Single single = context.ReadFromBlackboard<System.Single>()
		ProjectM.Behaviours.SharedField`1<System.Single> in1Register = this.In1Register

		System.Single single2 = context.ReadFromBlackboard<System.Single>(in1Register) //(SharedField`1 register)

		context.WriteToBlackboard<System.Single>()
		ulong local7 = 0
		return local7


