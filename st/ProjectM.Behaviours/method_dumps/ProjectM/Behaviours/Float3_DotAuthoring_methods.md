Type: Float3_DotAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_DotAuthoring
	System.Void .ctor(System.String in0Register, System.String in1Register, System.String outRegister)

		base..ctor()
		this.In0Register = in0Register
		this.In1Register = in1Register
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_DotAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String in0Register = this.In0Register
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(in0Register, 3) //(String guid, BlackboardRegisterType type)
		System.String in1Register = this.In1Register
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(in1Register, 3) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(outRegister, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Float3_Dot>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_DotAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 100


