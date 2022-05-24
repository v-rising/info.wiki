Type: CopyEntityReferenceAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CopyEntityReferenceAuthoring
	System.Void .ctor(System.String inRegister, System.String outRegister)

		base..ctor()
		this.InRegister = inRegister
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CopyEntityReferenceAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String inRegister = this.InRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(inRegister, 10) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.CopyEntityReference>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CopyEntityReferenceAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 79


