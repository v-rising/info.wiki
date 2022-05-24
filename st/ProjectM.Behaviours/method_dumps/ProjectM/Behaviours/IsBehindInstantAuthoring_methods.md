Type: IsBehindInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBehindInstantAuthoring
	System.Void .ctor(System.String position0Register, System.String position1Register, System.String direction1Register)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Position0Register = position0Register
		this.Position1Register = position1Register
		this.Direction1Register = direction1Register



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBehindInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String position0Register = this.Position0Register
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(position0Register, 3) //(String guid, BlackboardRegisterType type)
		System.String position1Register = this.Position1Register
		System.Int32 3 = 3

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(position1Register, 3) //(String guid, BlackboardRegisterType type)
		System.String direction1Register = this.Direction1Register
		System.Int32 3 = 3

		System.Int32 orAddRegister3 = blackboardBuilder.GetOrAddRegister(direction1Register, 3) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		base.RegisterReferencedField<Unity.Mathematics.float3>()
		orAddRegister = orAddRegister3

		base.RegisterReferencedField<Unity.Mathematics.float3>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.IsBehindInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBehindInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 47


