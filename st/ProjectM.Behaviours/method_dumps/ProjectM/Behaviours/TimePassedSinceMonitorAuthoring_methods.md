Type: TimePassedSinceMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceMonitorAuthoring
	System.Void .ctor(System.Double timeInSeconds, System.String register, System.Boolean invert)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0
		System.String register = this.Register
		System.Int32 13 = 13

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 13) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<System.Double>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TimePassedSinceMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 68


