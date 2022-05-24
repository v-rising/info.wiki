Type: RepeaterAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RepeaterAuthoring
	System.Void .ctor(ProjectM.Behaviours.RepeaterPolicy policy, ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] children)
		System.Int32 local3 = policy.value__

		base..ctor(children) //(BehaviourTreeNodeAuthoring[] children)
		this.Policy = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RepeaterAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.Behaviours.RepeaterPolicy policy = this.Policy

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.Repeater>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RepeaterAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 8


