Type: TeleportAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TeleportAuthoring
	System.Void .ctor(System.String positionRegister)

		base..ctor()
		this.PositionRegister = positionRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TeleportAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String positionRegister = this.PositionRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(positionRegister, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Teleport>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TeleportAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 152


