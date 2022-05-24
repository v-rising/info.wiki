Type: Float_LessThanInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_LessThanInstantAuthoring
	System.Void .ctor(System.Single value, System.String register)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.Value = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_LessThanInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single value = this.Value
		System.String register = this.Register
		System.Int32 1 = 1

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Float_LessThanInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_LessThanInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 21


