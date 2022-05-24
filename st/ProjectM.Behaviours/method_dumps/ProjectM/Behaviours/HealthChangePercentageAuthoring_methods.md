Type: HealthChangePercentageAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HealthChangePercentageAuthoring
	System.Void .ctor(System.Single amount)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Amount = amount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HealthChangePercentageAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single amount = this.Amount

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.HealthChangePercentage>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HealthChangePercentageAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 109


