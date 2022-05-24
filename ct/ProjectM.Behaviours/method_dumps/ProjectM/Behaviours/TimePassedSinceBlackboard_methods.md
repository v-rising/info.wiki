Type: TimePassedSinceBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboard
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Double double = context.ReadFromBlackboard<System.Double>()
		ProjectM.Behaviours.SharedField`1<System.Double> timeStampRegister = this.TimeStampRegister

		System.Double double2 = context.ReadFromBlackboard<System.Double>(timeStampRegister) //(SharedField`1 register)
		return 


