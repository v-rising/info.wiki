Type: ApproachPositionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachPositionAuthoring
	System.Void .ctor(System.Single targetMinDistance, System.Single targetMaxDistance, System.String positionRegister, System.Single targetGoalDistance, System.Boolean succeedOnTargetReached, System.Boolean freezeRotationWhenStationary)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.PositionRegister = positionRegister
		this.TargetMinDistance = targetMinDistance
		this.TargetMaxDistance = targetMaxDistance
		this.SucceedOnTargetReached = 0
		this.FreezeRotationWhenStationary = 0
		this.TargetGoalDistance = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachPositionAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single targetMinDistance = this.TargetMinDistance
		ulong local3 = 0
		System.Single targetMaxDistance = this.TargetMaxDistance
		System.String positionRegister = this.PositionRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(positionRegister, 3) //(String guid, BlackboardRegisterType type)
		System.Boolean succeedOnTargetReached = this.SucceedOnTargetReached
		System.Boolean freezeRotationWhenStationary = this.FreezeRotationWhenStationary

		base.RegisterReferencedField<Unity.Mathematics.float3>()
		targetMinDistance = local9

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.ApproachPosition>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachPositionAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 73


