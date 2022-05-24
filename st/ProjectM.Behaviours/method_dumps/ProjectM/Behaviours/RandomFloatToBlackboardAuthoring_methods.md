Type: RandomFloatToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomFloatToBlackboardAuthoring
	System.Void .ctor(System.Single minInclusive, System.Single maxExclusive, System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register
		this.MinInclusive = minInclusive
		this.MaxExclusive = maxExclusive



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomFloatToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single minInclusive = this.MinInclusive
		System.Single maxExclusive = this.MaxExclusive
		System.String register = this.Register
		System.Int32 1 = 1

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.RandomFloatToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomFloatToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 137


