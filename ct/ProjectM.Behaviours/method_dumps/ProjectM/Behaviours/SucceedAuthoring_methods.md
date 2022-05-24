Type: SucceedAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SucceedAuthoring
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SucceedAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Succeed>(local2) //(T value)
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SucceedAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 150


