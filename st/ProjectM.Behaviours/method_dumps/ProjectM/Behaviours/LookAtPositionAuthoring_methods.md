Type: LookAtPositionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtPositionAuthoring
	System.Void .ctor(System.Boolean succeedOnCompletion, System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.SucceedOnCompletion = succeedOnCompletion



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtPositionAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Boolean succeedOnCompletion = this.SucceedOnCompletion
		System.String register = this.Register
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.LookAtPosition>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtPositionAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 117


