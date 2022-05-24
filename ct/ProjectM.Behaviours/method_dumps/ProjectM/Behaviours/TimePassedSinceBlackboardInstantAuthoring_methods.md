Type: TimePassedSinceBlackboardInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring
	System.Void .ctor(System.String timeInSecondsRegister, System.String timeStampRegister)

		base..ctor()
		this.TimeInSecondsRegister = timeInSecondsRegister
		this.TimeStampRegister = timeStampRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String timeInSecondsRegister = this.TimeInSecondsRegister
		System.Int32 13 = 13

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(timeInSecondsRegister, 13) //(String guid, BlackboardRegisterType type)
		System.String timeStampRegister = this.TimeStampRegister
		System.Int32 13 = 13

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(timeStampRegister, 13) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Double>()

		base.RegisterReferencedField<System.Double>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TimePassedSinceBlackboardInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 69


