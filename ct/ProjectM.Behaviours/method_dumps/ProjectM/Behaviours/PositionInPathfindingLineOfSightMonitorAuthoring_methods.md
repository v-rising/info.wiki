Type: PositionInPathfindingLineOfSightMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitorAuthoring
	System.Void .ctor(System.Boolean ignoreSize, System.String positionRegister, System.Boolean invert)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.PositionRegister = positionRegister
		this.IgnoreSize = ignoreSize
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0
		System.Boolean ignoreSize = this.IgnoreSize
		System.String positionRegister = this.PositionRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(positionRegister, 3) //(String guid, BlackboardRegisterType type)
		System.Boolean invert = this.Invert

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitor>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 40


