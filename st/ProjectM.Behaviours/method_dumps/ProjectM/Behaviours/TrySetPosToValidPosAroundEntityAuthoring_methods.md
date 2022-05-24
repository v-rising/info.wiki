Type: TrySetPosToValidPosAroundEntityAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetPosToValidPosAroundEntityAuthoring
	System.Void .ctor(System.Single range, System.String entityRegister, System.String posRegister)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.EntityRegister = entityRegister
		this.Range = range
		this.PosRegister = posRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetPosToValidPosAroundEntityAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single range = this.Range
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.String posRegister = this.PosRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(posRegister, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.TrySetPosToValidPosAroundEntity>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetPosToValidPosAroundEntityAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 163


