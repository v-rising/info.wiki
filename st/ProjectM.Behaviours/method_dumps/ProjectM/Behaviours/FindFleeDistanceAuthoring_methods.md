Type: FindFleeDistanceAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindFleeDistanceAuthoring
	System.Void .ctor(System.Single minDistance, System.Single maxDistance, System.String avoidPos, System.String outRegister)

		base..ctor(null) //(BehaviourTreeNodeAuthoring[] children)
		this.AvoidPos = avoidPos
		this.MinDistance = minDistance
		this.MaxDistance = maxDistance
		this.OutRegister = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindFleeDistanceAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single minDistance = this.MinDistance
		System.Single maxDistance = this.MaxDistance
		System.String avoidPos = this.AvoidPos
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(avoidPos, 3) //(String guid, BlackboardRegisterType type)
		System.String outRegister = this.OutRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(outRegister, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.FindFleeDistance>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindFleeDistanceAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 93


