Type: EntityInPathfindingLineOfSightInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring
	System.Void .ctor(System.Boolean ignoreSize, System.String entityRegister)

		base..ctor()
		this.EntityRegister = entityRegister
		this.IgnoreSize = ignoreSize



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Boolean ignoreSize = this.IgnoreSize
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EntityInPathfindingLineOfSightInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 37


