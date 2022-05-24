Type: IsInFollowModeMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInFollowModeMonitorAuthoring
	System.Void .ctor(ProjectM.FollowMode mode, System.Boolean invert)
		System.Int32 local3 = mode.value__

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Mode = local3
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInFollowModeMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.FollowMode mode = this.Mode
		System.Boolean invert = this.Invert

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.IsInFollowModeMonitor>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInFollowModeMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 56


