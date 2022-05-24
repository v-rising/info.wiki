Type: HasAggroTargetMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HasAggroTargetMonitorAuthoring
	System.Void .ctor(System.Boolean invert)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HasAggroTargetMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Boolean invert = this.Invert

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.HasAggroTargetMonitor>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HasAggroTargetMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 24


