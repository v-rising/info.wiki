Type: PatrolApproachPositionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolApproachPositionAuthoring
	System.Void .ctor(System.Single seekedDistance, System.String positionRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.PositionRegister = positionRegister
		this.SeekedDistance = seekedDistance



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolApproachPositionAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single seekedDistance = this.SeekedDistance
		System.String positionRegister = this.PositionRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(positionRegister, 3) //(String guid, BlackboardRegisterType type)

		System.String string = base.NewGuid()

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(string, "IsStationary", 11) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<System.Boolean>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PatrolApproachPosition>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolApproachPositionAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 74


