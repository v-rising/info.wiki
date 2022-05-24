Type: RandomSelectorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomSelectorAuthoring
	System.Void .ctor(ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] children)

		base..ctor(children) //(BehaviourTreeNodeAuthoring[] children)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomSelectorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)

		System.String string = base.NewGuid()

		System.Int32 orAddRegister = blackboardBuilder.GetOrAddRegister(string, "Tries", 5) //(String guid, String name, BlackboardRegisterType type)

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.RandomSelector>()
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RandomSelectorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 4


