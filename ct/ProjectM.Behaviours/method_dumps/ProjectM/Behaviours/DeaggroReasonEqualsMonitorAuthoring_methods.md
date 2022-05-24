Type: DeaggroReasonEqualsMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DeaggroReasonEqualsMonitorAuthoring
	System.Void .ctor(ProjectM.DeaggroReason value, System.Boolean invert)
		System.Int32 local3 = value.value__

		base..ctor()
		this.Value = local3
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DeaggroReasonEqualsMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.DeaggroReason value = this.Value
		System.Boolean invert = this.Invert

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.DeaggroReasonEqualsMonitor>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DeaggroReasonEqualsMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 16


