Type: DeaggroReasonEqualsInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DeaggroReasonEqualsInstantAuthoring
	System.Void .ctor(ProjectM.DeaggroReason value)
		System.Int32 local2 = value.value__

		base..ctor()
		this.Value = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DeaggroReasonEqualsInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.DeaggroReason value = this.Value

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.DeaggroReasonEqualsInstant>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DeaggroReasonEqualsInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 15


