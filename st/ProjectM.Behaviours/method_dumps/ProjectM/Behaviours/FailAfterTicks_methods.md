Type: FailAfterTicks


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FailAfterTicks
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local3 = 0
		ProjectM.Behaviours.PrivateField`1<System.Int32> elapsedTicksRegister = this.ElapsedTicksRegister

		context.WriteToBlackboard<System.Int32>(elapsedTicksRegister, local3) //(PrivateField`1 register, T value)
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FailAfterTicks
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<System.Int32> elapsedTicksRegister = this.ElapsedTicksRegister

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>(elapsedTicksRegister) //(PrivateField`1 register)
		ProjectM.Behaviours.PrivateField`1<System.Int32> elapsedTicksRegister2 = this.ElapsedTicksRegister
		System.Int32 local6 = int32 + 1

		context.WriteToBlackboard<System.Int32>(elapsedTicksRegister2, local6) //(PrivateField`1 register, T value)
		System.Boolean local8 = local6 != constant8
		local8 += 1
		return local8


