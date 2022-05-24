Type: PrintBlackboardInt4Authoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt4Authoring
	System.Void .ctor(System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt4Authoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 8 = 8

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 8) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.int4>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PrintBlackboardInt4>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt4Authoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 131


