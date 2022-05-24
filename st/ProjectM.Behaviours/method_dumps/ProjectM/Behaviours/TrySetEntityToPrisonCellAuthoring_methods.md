Type: TrySetEntityToPrisonCellAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring
	System.Void .ctor(System.String outRegister)

		base..ctor()
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String outRegister = this.OutRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(outRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TrySetEntityToPrisonCell>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 162


