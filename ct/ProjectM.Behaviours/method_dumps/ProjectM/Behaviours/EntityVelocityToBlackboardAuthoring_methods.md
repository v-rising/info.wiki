Type: EntityVelocityToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityVelocityToBlackboardAuthoring
	System.Void .ctor(System.String entityRegister, System.String outRegister)

		base..ctor()
		this.EntityRegister = entityRegister
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityVelocityToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outRegister, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EntityVelocityToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityVelocityToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 89


