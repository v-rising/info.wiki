Type: IsBusyInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBusyInstantAuthoring
	System.Void .ctor()

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBusyInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.IsBusyInstant>(local2) //(T value)
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBusyInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 51


