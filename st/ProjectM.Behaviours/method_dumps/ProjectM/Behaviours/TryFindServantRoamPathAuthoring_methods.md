Type: TryFindServantRoamPathAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindServantRoamPathAuthoring
	System.Void .ctor(System.String outPosition, System.String outPathRequestEntityRegister)

		base..ctor()
		this.OutPosition = outPosition
		this.OutPathRequestEntityRegister = outPathRequestEntityRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindServantRoamPathAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String outPosition = this.OutPosition
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(outPosition, 3) //(String guid, BlackboardRegisterType type)
		System.String outPathRequestEntityRegister = this.OutPathRequestEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outPathRequestEntityRegister, 10) //(String guid, BlackboardRegisterType type)

		System.String string = base.NewGuid()

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(string, "PreviousCastleFloorEntity", 10) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<Unity.Entities.Entity>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TryFindServantRoamPath>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindServantRoamPathAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 155


