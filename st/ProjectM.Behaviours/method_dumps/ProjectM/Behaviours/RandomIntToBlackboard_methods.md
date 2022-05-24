Type: RandomIntToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomIntToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.Random random = jobData.GetRandom()
		System.Int32 maxExclusive = this.MaxExclusive
		System.UInt32 local6 = random.state
		maxExclusive -= constant4
		System.UInt32 local8 = random.state
		System.UInt32 local9 = random.state
		System.UInt32 local10 = random.state

		jobData.SetRandom()
		ProjectM.Behaviours.SharedField`1<System.Int32> register = this.Register
		System.UInt32 local12 = local8 * maxExclusive
		local12 += constant4

		context.WriteToBlackboard<System.Int32>(register, local12) //(SharedField`1 register, T value)
		ulong local13 = 0
		return local13


