Type: SetPosToRandomTileAroundBlackboardPosAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring
	System.Void .ctor(System.Single minRadius, System.Single maxRadius, System.String inRegister, System.String outRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.InRegister = inRegister
		this.MinRadius = minRadius
		this.MaxRadius = maxRadius
		this.OutRegister = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single minRadius = this.MinRadius
		System.Single maxRadius = this.MaxRadius
		System.String inRegister = this.InRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(inRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outRegister, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPos>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 147


