Type: Bool_SetAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_SetAuthoring
	System.Void .ctor(System.Boolean value, System.String register)

		base..ctor()
		this.Register = register
		this.Value = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_SetAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Boolean value = this.Value
		System.String register = this.Register
		System.Int32 11 = 11

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 11) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Boolean>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Bool_Set>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Bool_SetAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 76


