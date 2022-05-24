Type: Float3_LengthSqToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_LengthSqToBlackboardAuthoring
	System.Void .ctor(System.String inRegister, System.String outRegister)

		base..ctor()
		this.InRegister = inRegister
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_LengthSqToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String inRegister = this.InRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(inRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outRegister, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Float3_LengthSqToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_LengthSqToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 101


