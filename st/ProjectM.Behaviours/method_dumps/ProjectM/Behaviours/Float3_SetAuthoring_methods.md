Type: Float3_SetAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_SetAuthoring
	System.Void .ctor(Unity.Mathematics.float3 value, System.String register)

		base..ctor()
		System.Single single = value.z
		this.Value.z = single
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_SetAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single single = this.Value.z
		System.String register = this.Register
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Float3_Set>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_SetAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 97


