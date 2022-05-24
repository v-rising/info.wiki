Type: SucceedAfterTicksAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SucceedAfterTicksAuthoring
	System.Void .ctor(System.Int32 ticks)

		base..ctor()
		this.Ticks = ticks
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SucceedAfterTicksAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Int32 ticks = this.Ticks

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "ElapsedTicksRegister", 5) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Int32>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.SucceedAfterTicks>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SucceedAfterTicksAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 151


