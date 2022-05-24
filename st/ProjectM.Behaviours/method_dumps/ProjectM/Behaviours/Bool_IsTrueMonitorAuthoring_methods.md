Type: Bool_IsTrueMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrueMonitorAuthoring
	System.Void .ctor(System.String register, System.Boolean invert)

		base..ctor()
		this.Register = register
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrueMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 11 = 11

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 11) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<System.Boolean>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Bool_IsTrueMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrueMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 12


