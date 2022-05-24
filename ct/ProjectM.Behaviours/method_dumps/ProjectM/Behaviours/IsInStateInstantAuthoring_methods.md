Type: IsInStateInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInStateInstantAuthoring
	System.Void .ctor(ProjectM.Behaviours.GenericEnemyState state, ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] children)
		System.Int32 local3 = state.value__

		base..ctor(children) //(BehaviourTreeNodeAuthoring[] children)
		this.State = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInStateInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.Behaviours.GenericEnemyState state = this.State

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.IsInStateInstant>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsInStateInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 114


