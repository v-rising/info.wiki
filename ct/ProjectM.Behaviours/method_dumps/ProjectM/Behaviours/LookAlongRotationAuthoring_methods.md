Type: LookAlongRotationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAlongRotationAuthoring
	System.Void .ctor(System.Boolean succeedOnCompletion, System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.SucceedOnCompletion = succeedOnCompletion



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAlongRotationAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Boolean succeedOnCompletion = this.SucceedOnCompletion
		System.String register = this.Register
		System.Int32 9 = 9

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 9) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.quaternion>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.LookAlongRotation>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAlongRotationAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 118


