Type: IsInFollowModeInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInFollowModeInstantAuthoring
	System.Void .ctor(ProjectM.FollowMode mode)
		System.Int32 local2 = mode.value__

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Mode = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInFollowModeInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.FollowMode mode = this.Mode

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.IsInFollowModeInstant>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInFollowModeInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 55


