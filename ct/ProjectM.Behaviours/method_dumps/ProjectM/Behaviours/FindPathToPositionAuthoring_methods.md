Type: FindPathToPositionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathToPositionAuthoring
	System.Void .ctor(System.String targetPosRegister, System.String pathRequestEntityRegister, System.Int32 maxExpansionsOverride)

		base..ctor()
		this.TargetPosRegister = targetPosRegister
		this.PathRequestEntityRegister = pathRequestEntityRegister
		this.MaxExpansionsOverride = maxExpansionsOverride
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathToPositionAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String targetPosRegister = this.TargetPosRegister
		System.Int32 3 = 3

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(targetPosRegister, 3) //(String guid, BlackboardRegisterType type)
		System.String pathRequestEntityRegister = this.PathRequestEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(pathRequestEntityRegister, 10) //(String guid, BlackboardRegisterType type)
		System.Int32 maxExpansionsOverride = this.MaxExpansionsOverride

		base.RegisterReferencedField<Unity.Mathematics.float3>()
		maxExpansionsOverride = orAddRegister2

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.FindPathToPosition>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathToPositionAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 95


