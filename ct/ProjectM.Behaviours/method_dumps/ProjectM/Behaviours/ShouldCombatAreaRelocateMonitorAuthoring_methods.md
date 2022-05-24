Type: ShouldCombatAreaRelocateMonitorAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldCombatAreaRelocateMonitorAuthoring
	System.Void .ctor(System.Single combatAreaRelocateDistance, System.Boolean invert)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		base..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		this.CombatAreaRelocateDistance = combatAreaRelocateDistance
		this.Invert = invert
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldCombatAreaRelocateMonitorAuthoring
	System.Byte[] Serialize(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.Single combatAreaRelocateDistance = this.CombatAreaRelocateDistance
		System.Boolean invert = this.Invert

		System.Byte[] byteArray = ProjectM.Behaviours.BehaviourTreeUtility.Serialize<ProjectM.Behaviours.ShouldCombatAreaRelocateMonitor>()
		return byteArray



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldCombatAreaRelocateMonitorAuthoring
	ProjectM.Behaviours.BehaviourTreeNodeType get_NodeType()
		return 64


