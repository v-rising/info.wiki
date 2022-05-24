Type: Delay


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Delay
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.Random random = jobData.GetRandom()
		System.UInt32 local5 = random.state
		System.UInt32 local7 = random.state
		ulong local8 = 0
		System.UInt32 local9 = random.state
		System.UInt32 local10 = random.state

		jobData.SetRandom()
		ProjectM.Behaviours.PrivateField`1<System.Single> durationRegister = this.DurationRegister

		context.WriteToBlackboard<System.Single>(durationRegister, local8) //(PrivateField`1 register, T value)
		ProjectM.Behaviours.PrivateField`1<System.Single> elapsedRegister = this.ElapsedRegister

		context.WriteToBlackboard<System.Single>(elapsedRegister, local8) //(PrivateField`1 register, T value)
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Delay
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<System.Single> elapsedRegister = this.ElapsedRegister

		System.Single single = context.ReadFromBlackboard<System.Single>(elapsedRegister) //(PrivateField`1 register)
		ProjectM.Behaviours.PrivateField`1<System.Single> durationRegister = this.DurationRegister

		System.Single single2 = context.ReadFromBlackboard<System.Single>(durationRegister) //(PrivateField`1 register)

		if (single < single2)

		    context.WriteToBlackboard<System.Single>()
		else
		    ulong local8 = 0
		endif
        
		return local8


