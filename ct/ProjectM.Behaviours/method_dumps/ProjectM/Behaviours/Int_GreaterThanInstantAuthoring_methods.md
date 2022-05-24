Type: Int_GreaterThanInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThanInstantAuthoring
	System.Void .ctor(System.Int32 value, System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.Value = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThanInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Int32 value = this.Value
		System.String register = this.Register
		System.Int32 5 = 5

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 5) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Int32>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Int_GreaterThanInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_GreaterThanInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 43


