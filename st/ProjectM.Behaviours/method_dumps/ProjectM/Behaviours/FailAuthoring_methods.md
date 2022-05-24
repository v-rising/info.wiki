Type: FailAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FailAuthoring
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FailAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Fail>(local2) //(T value)
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FailAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 91


