Type: ShouldCombatAreaRelocateInstantAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldCombatAreaRelocateInstantAuthoring
	System.Void .ctor(System.Single combatAreaRelocateDistance)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.CombatAreaRelocateDistance = combatAreaRelocateDistance
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldCombatAreaRelocateInstantAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single combatAreaRelocateDistance = this.CombatAreaRelocateDistance

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.ShouldCombatAreaRelocateInstant>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldCombatAreaRelocateInstantAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 63


