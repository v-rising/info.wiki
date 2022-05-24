Type: EntityInPathfindingLineOfSightMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitorAuthoring
	System.Void .ctor(System.Boolean ignoreSize, System.String entityRegister, System.Boolean invert)

		base..ctor()
		this.EntityRegister = entityRegister
		this.IgnoreSize = ignoreSize
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0
		System.Boolean ignoreSize = this.IgnoreSize
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 38


