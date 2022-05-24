Type: ElapsedTimeToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring
	System.Void .ctor(System.String register)

		base..ctor()
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 13 = 13

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 13) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Double>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.ElapsedTimeToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 86


