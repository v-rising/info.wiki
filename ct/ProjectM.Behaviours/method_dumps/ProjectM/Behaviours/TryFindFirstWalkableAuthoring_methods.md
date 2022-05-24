Type: TryFindFirstWalkableAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindFirstWalkableAuthoring
	System.Void .ctor(System.String startRegister, System.String endRegister, System.String mapCollisionRadiusRegister, System.String outRegister)

		base..ctor()
		this.StartRegister = startRegister
		this.EndRegister = endRegister
		this.MapCollisionRadiusRegister = mapCollisionRadiusRegister
		this.OutRegister = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindFirstWalkableAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String startRegister = this.StartRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(startRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String endRegister = this.EndRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(endRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String mapCollisionRadiusRegister = this.MapCollisionRadiusRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(mapCollisionRadiusRegister, 1) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister4 = blackboardBuilder.GetOrAddRegister(outRegister, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<System.Single>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TryFindFirstWalkable>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindFirstWalkableAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 154


