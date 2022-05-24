Type: PrintBlackboardInt3Authoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt3Authoring
	System.Void .ctor(System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt3Authoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 7 = 7

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 7) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.int3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PrintBlackboardInt3>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt3Authoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 130


