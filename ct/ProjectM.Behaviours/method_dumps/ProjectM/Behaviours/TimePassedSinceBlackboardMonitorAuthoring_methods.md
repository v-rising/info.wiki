Type: TimePassedSinceBlackboardMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboardMonitorAuthoring
	System.Void .ctor(System.String timeInSecondsRegister, System.String timeStampRegister, System.Boolean invert)

		base..ctor()
		this.TimeInSecondsRegister = timeInSecondsRegister
		this.TimeStampRegister = timeStampRegister
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboardMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0
		System.String timeInSecondsRegister = this.TimeInSecondsRegister
		System.Int32 13 = 13

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(timeInSecondsRegister, 13) //(String guid, BlackboardRegisterType type)
		System.String timeStampRegister = this.TimeStampRegister
		System.Int32 13 = 13

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(timeStampRegister, 13) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<System.Double>()

		base.RegisterReferencedField<System.Double>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TimePassedSinceBlackboardMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboardMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 70


