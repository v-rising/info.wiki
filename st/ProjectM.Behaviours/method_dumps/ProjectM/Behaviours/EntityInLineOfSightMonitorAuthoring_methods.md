Type: EntityInLineOfSightMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSightMonitorAuthoring
	System.Void .ctor(System.String entityRegister, System.Boolean invert)

		base..ctor()
		this.EntityRegister = entityRegister
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSightMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EntityInLineOfSightMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSightMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 34


