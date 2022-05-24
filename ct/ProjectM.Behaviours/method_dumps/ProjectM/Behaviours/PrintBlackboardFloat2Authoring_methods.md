Type: PrintBlackboardFloat2Authoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardFloat2Authoring
	System.Void .ctor(System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardFloat2Authoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 2 = 2

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 2) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float2>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PrintBlackboardFloat2>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardFloat2Authoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 125


