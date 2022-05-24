Type: ShouldResetFollowStateAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldResetFollowStateAuthoring
	System.Void .ctor()

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldResetFollowStateAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "PreviousMode", 5) //(String guid, String name, BlackboardRegisterType type)

		System.String string2 = base.NewGuid()

		System.Int32 orAddRegister2 = blackboardBuilder.GetOrAddRegister(string2, "PreviousStationary", 11) //(String guid, String name, BlackboardRegisterType type)

		base.RegisterReferencedField<System.Int32>()

		base.RegisterReferencedField<System.Boolean>()

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.ShouldResetFollowState>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldResetFollowStateAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 148


