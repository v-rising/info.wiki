Type: LookAlongSpawnRotationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAlongSpawnRotationAuthoring
	System.Void .ctor(System.Boolean succeedOnCompletion)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.SucceedOnCompletion = succeedOnCompletion
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAlongSpawnRotationAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Boolean succeedOnCompletion = this.SucceedOnCompletion

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.LookAlongSpawnRotation>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookAlongSpawnRotationAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 119


