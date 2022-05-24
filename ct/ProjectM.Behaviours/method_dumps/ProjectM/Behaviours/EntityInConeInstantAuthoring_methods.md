Type: EntityInConeInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInConeInstantAuthoring
	System.Void .ctor(System.String entityRegister, System.Single coneAngle, System.Single coneRotationOffset, System.Single coneRadius)

		base..ctor()
		this.EntityRegister = entityRegister
		this.ConeAngle = coneAngle
		this.ConeRotationOffset = coneRotationOffset
		this.ConeRadius = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInConeInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.Single coneAngle = this.ConeAngle
		coneAngle = local6
		coneAngle = local7

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EntityInConeInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInConeInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 17


