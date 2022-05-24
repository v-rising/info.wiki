Type: Float_SubtractAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_SubtractAuthoring
	System.Void .ctor(System.String in0Register, System.String in1Register, System.String resultRegister)

		base..ctor()
		this.In0Register = in0Register
		this.In1Register = in1Register
		this.ResultRegister = resultRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_SubtractAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String in0Register = this.In0Register
		System.Int32 1 = 1

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(in0Register, 1) //(String guid, BlackboardRegisterType type)
		System.String in1Register = this.In1Register
		System.Int32 1 = 1

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(in1Register, 1) //(String guid, BlackboardRegisterType type)
		System.String resultRegister = this.ResultRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(resultRegister, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Single>()

		base.RegisterReferencedField<System.Single>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Float_Subtract>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float_SubtractAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 104


