Type: Int_Add


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_Add
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<System.Int32> register = this.Register

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>(register) //(SharedField`1 register)
		 += int32

		context.WriteToBlackboard<System.Int32>()
		ulong local6 = 0
		return local6


