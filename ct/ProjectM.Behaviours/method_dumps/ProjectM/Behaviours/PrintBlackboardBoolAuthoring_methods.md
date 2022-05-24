Type: PrintBlackboardBoolAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardBoolAuthoring
	System.Void .ctor(System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardBoolAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 11 = 11

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 11) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Boolean>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PrintBlackboardBool>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardBoolAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 132


