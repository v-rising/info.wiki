Type: TimePassedSinceInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceInstantAuthoring
	System.Void .ctor(System.Double timeInSeconds, System.String register)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 13 = 13

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 13) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Double>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TimePassedSinceInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TimePassedSinceInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 67


