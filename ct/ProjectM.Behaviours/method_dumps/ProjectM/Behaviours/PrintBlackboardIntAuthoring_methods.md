Type: PrintBlackboardIntAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardIntAuthoring
	System.Void .ctor(System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardIntAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 5 = 5

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 5) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Int32>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PrintBlackboardInt>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardIntAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 128


