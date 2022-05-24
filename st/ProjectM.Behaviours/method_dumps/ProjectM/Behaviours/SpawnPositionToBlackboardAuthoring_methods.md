Type: SpawnPositionToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring
	System.Void .ctor(System.String register)

		base..ctor()
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.SpawnPositionToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 149


