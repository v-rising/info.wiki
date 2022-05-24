Type: IsMovingInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsMovingInstantAuthoring
	System.Void .ctor()

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsMovingInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "LastPositionRegister", 2) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<Unity.Mathematics.float2>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.IsMovingInstant>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsMovingInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 57


