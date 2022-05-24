Type: ApproachEntityAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachEntityAuthoring
	System.Void .ctor(System.Single targetMinDistance, System.Single targetMaxDistance, System.String entityRegister, System.Single targetGoalDistance, System.Boolean succeedOnTargetReached)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.EntityRegister = entityRegister
		this.TargetMinDistance = targetMinDistance
		this.TargetMaxDistance = targetMaxDistance
		this.TargetGoalDistance = 0
		this.SucceedOnTargetReached = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachEntityAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single targetMinDistance = this.TargetMinDistance
		ulong local3 = 0
		System.Single targetMaxDistance = this.TargetMaxDistance
		System.String entityRegister = this.EntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(entityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.Boolean succeedOnTargetReached = this.SucceedOnTargetReached

		base.RegisterReferencedField<Unity.Entities.Entity>()
		targetMinDistance = local9

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.ApproachEntity>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachEntityAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 72


