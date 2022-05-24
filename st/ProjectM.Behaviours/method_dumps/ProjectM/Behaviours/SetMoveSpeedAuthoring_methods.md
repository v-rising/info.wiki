Type: SetMoveSpeedAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetMoveSpeedAuthoring
	System.Void .ctor(ProjectM.AiMoveSpeed speed)
		System.Int32 local2 = speed.value__

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.Speed = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetMoveSpeedAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		ProjectM.AiMoveSpeed speed = this.Speed

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.SetMoveSpeed>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetMoveSpeedAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 145


