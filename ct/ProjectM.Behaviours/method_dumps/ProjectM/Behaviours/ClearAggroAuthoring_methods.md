Type: ClearAggroAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ClearAggroAuthoring
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ClearAggroAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.ClearAggro>(local2) //(T value)
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ClearAggroAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 77


