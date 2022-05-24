Type: PatrolTeleportAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolTeleportAuthoring
	System.Void .ctor(System.String positionRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.PositionRegister = positionRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolTeleportAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String positionRegister = this.PositionRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(positionRegister, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PatrolTeleport>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolTeleportAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 122


