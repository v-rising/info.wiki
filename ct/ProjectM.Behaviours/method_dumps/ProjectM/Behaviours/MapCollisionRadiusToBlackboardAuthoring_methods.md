Type: MapCollisionRadiusToBlackboardAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring
	System.Void .ctor(System.String outRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.OutRegister = outRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String outRegister = this.OutRegister
		System.Int32 1 = 1

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(outRegister, 1) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Single>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.MapCollisionRadiusToBlackboard>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 120


