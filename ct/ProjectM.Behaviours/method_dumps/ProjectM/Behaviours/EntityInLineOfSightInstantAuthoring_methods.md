Type: EntityInLineOfSightInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring
	System.Void .ctor(System.String entityRegister)

		base..ctor()
		this.EntityRegister = entityRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.EntityInLineOfSightInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 33


