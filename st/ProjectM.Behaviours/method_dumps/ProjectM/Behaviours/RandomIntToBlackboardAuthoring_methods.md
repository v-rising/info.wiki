Type: RandomIntToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomIntToBlackboardAuthoring
	System.Void .ctor(System.Int32 minInclusive, System.Int32 maxExclusive, System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.MinInclusive = minInclusive
		this.MaxExclusive = maxExclusive



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomIntToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Int32 minInclusive = this.MinInclusive
		System.Int32 maxExclusive = this.MaxExclusive
		System.String register = this.Register
		System.Int32 5 = 5

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 5) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Int32>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.RandomIntToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomIntToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 138


