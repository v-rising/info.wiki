Type: CopyFloat3Authoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CopyFloat3Authoring
	System.Void .ctor(System.String inRegister, System.String outRegister)

		base..ctor()
		this.InRegister = inRegister
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CopyFloat3Authoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String inRegister = this.InRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(inRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outRegister, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.CopyFloat3>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CopyFloat3Authoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 80


