Type: SucceedAfterTicks


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SucceedAfterTicks
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local3 = 0
		ProjectM.Behaviours.PrivateField`1<System.Int32> elapsedTicksRegister = this.ElapsedTicksRegister

		context.WriteToBlackboard<System.Int32>(elapsedTicksRegister, local3) //(PrivateField`1 register, T value)
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SucceedAfterTicks
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<System.Int32> elapsedTicksRegister = this.ElapsedTicksRegister

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>(elapsedTicksRegister) //(PrivateField`1 register)

		if (constant6 != int32)
		    System.Int32 local5 = int32 + 1
		    ProjectM.Behaviours.PrivateField`1<System.Int32> elapsedTicksRegister2 = this.ElapsedTicksRegister

		    context.WriteToBlackboard<System.Int32>(elapsedTicksRegister2, local5) //(PrivateField`1 register, T value)
		    return 2
		endif
        
		ulong local7 = 0
		return local7


