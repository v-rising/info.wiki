Type: Float2_SetAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float2_SetAuthoring
	System.Void .ctor(Unity.Mathematics.float2 value, System.String register)

		base..ctor()
		this.Value = value
		this.Value.y = 0
		this.Register = register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float2_SetAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		Unity.Mathematics.float2 value = this.Value
		System.Single single = this.Value.y
		System.String register = this.Register
		System.Int32 2 = 2

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(register, 2) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float2>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Float2_Set>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float2_SetAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 96


