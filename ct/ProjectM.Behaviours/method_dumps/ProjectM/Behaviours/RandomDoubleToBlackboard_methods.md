Type: RandomDoubleToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomDoubleToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.Random random = jobData.GetRandom()
		System.UInt32 local5 = random.state
		System.UInt32 local6 = random.state
		System.UInt32 local7 = random.state
		System.UInt32 local8 = random.state
		System.UInt32 local9 = random.state
		System.UInt32 local10 = random.state
		ulong local11 = 0
		System.UInt32 local12 = random.state
		System.UInt32 local13 = random.state

		jobData.SetRandom()
		ProjectM.Behaviours.SharedField`1<System.Double> register = this.Register

		context.WriteToBlackboard<System.Double>(register, local11) //(SharedField`1 register, T value)
		ulong local15 = 0
		return local15


