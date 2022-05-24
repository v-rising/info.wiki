Type: RandomFloatToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomFloatToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.Random random = jobData.GetRandom()
		System.UInt32 local5 = random.state
		System.UInt32 local7 = random.state
		ulong local8 = 0
		System.UInt32 local9 = random.state
		System.UInt32 local10 = random.state

		jobData.SetRandom()
		ProjectM.Behaviours.SharedField`1<System.Single> register = this.Register

		context.WriteToBlackboard<System.Single>(register, local8) //(SharedField`1 register, T value)
		ulong local12 = 0
		return local12


