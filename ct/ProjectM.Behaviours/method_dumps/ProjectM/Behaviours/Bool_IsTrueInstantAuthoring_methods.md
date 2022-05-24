Type: Bool_IsTrueInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrueInstantAuthoring
	System.Void .ctor(System.String register)

		base..ctor()
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrueInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 11 = 11

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 11) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Boolean>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Bool_IsTrueInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_IsTrueInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 11


