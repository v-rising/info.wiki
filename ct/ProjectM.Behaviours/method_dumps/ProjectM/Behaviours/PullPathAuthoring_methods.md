Type: PullPathAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PullPathAuthoring
	System.Void .ctor(System.String pathRequestEntityRegister)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.PathRequestEntityRegister = pathRequestEntityRegister



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PullPathAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String pathRequestEntityRegister = this.PathRequestEntityRegister
		System.Int32 10 = 10

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(pathRequestEntityRegister, 10) //(String guid, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Entities.Entity>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.PullPath>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PullPathAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 135


