Type: EntityInConeMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInConeMonitorAuthoring
	System.Void .ctor(System.String entityRegister, System.Single coneAngle, System.Single coneRotationOffset, System.Single coneRadius, System.Boolean invert)

		base..ctor()
		this.EntityRegister = entityRegister
		this.ConeAngle = coneAngle
		this.ConeRotationOffset = coneRotationOffset
		this.ConeRadius = 0
		this.Invert = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInConeMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert
		System.Single coneAngle = this.ConeAngle
		coneAngle = local8
		coneAngle = local9

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EntityInConeMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInConeMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 18


