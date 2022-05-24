Type: MinionCountToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.MinionCountToBlackboardAuthoring
	System.Void .ctor(System.String outRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.MinionCountToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String outRegister = this.OutRegister
		System.Int32 5 = 5

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(outRegister, 5) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Int32>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.MinionCountToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.MinionCountToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 121


