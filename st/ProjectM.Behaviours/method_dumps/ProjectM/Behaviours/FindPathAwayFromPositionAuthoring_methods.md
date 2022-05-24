Type: FindPathAwayFromPositionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathAwayFromPositionAuthoring
	System.Void .ctor(System.String targetDistanceRegister, System.String positionRegister, System.String pathRequestEntityRegister)

		base..ctor()
		this.TargetDistanceRegister = targetDistanceRegister
		this.PositionRegister = positionRegister
		this.PathRequestEntityRegister = pathRequestEntityRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathAwayFromPositionAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String targetDistanceRegister = this.TargetDistanceRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(targetDistanceRegister, 1) //(String guid, BlackboardRegisterType type)
		System.String positionRegister = this.PositionRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(positionRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String pathRequestEntityRegister = this.PathRequestEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(pathRequestEntityRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Single>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.FindPathAwayFromPosition>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathAwayFromPositionAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 94


