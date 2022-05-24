Type: LookAtEntityAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtEntityAuthoring
	System.Void .ctor(System.Boolean succeedOnCompletion, System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.SucceedOnCompletion = succeedOnCompletion



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtEntityAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Boolean succeedOnCompletion = this.SucceedOnCompletion
		System.String register = this.Register
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.LookAtEntity>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAtEntityAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 116


