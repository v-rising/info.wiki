Type: TransitionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TransitionAuthoring
	System.Void .ctor(ProjectM.Behaviours.GenericEnemyState newState, ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] children)
		System.Int32 local3 = newState.value__

		base..ctor(children) //(BehaviourTreeNodeAuthoring[] children)
		this.NewState = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TransitionAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.Behaviours.GenericEnemyState newState = this.NewState

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Transition>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TransitionAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 10


