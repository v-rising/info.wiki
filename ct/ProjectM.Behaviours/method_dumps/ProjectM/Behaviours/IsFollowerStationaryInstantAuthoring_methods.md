Type: IsFollowerStationaryInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsFollowerStationaryInstantAuthoring
	System.Void .ctor()

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsFollowerStationaryInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ulong local2 = 0

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.IsFollowerStationaryInstant>(local2) //(T value)
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsFollowerStationaryInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 53


