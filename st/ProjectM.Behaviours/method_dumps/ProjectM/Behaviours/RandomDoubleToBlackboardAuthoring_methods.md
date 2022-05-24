Type: RandomDoubleToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomDoubleToBlackboardAuthoring
	System.Void .ctor(System.Double minInclusive, System.Double maxExclusive, System.String register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomDoubleToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Double minInclusive = this.MinInclusive
		System.String register = this.Register
		System.Int32 13 = 13

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 13) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Double>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.RandomDoubleToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomDoubleToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 136


