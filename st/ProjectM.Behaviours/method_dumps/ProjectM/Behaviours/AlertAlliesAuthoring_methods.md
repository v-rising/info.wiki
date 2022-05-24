Type: AlertAlliesAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AlertAlliesAuthoring
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AlertAlliesAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.AlertAllies>(local2) //(T value)
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AlertAlliesAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 71


