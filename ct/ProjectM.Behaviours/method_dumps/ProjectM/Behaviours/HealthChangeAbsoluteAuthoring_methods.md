Type: HealthChangeAbsoluteAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HealthChangeAbsoluteAuthoring
	System.Void .ctor(System.Int32 amount)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Amount = amount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HealthChangeAbsoluteAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Int32 amount = this.Amount

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.HealthChangeAbsolute>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HealthChangeAbsoluteAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 110


