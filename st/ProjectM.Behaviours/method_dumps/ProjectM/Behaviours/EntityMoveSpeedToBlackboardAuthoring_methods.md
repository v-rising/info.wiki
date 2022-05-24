Type: EntityMoveSpeedToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityMoveSpeedToBlackboardAuthoring
	System.Void .ctor(System.String register, System.String outRegister)

		base..ctor()
		this.Register = register
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityMoveSpeedToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String register = this.Register
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 10) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outRegister, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EntityMoveSpeedToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityMoveSpeedToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 87


