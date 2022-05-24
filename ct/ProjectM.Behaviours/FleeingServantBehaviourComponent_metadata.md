Type: ProjectM.FleeingServantBehaviourComponent:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeComponent

	Interfaces:

	Static Field: MIN_DESTINATION_WAIT_TIME
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: MAX_DESTINATION_WAIT_TIME
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Field: GenericFleeingBehaviour
		Type: ProjectM.GenericFleeingBehaviourComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CastOptionsOverride
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DecayDamagePercentage
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DecayDamageFrequency
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: RegenerateHealthPercentage
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RegenerateHealthFrequency
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: BuildTree:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0283EA70
		Ram Offset 0x18283fc70
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x028404B0
		Ram Offset 0x1828416b0
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0283FD40
		Ram Offset 0x182840f40
		Virtual Method Slot: 65535

	Method: WalkToDestination:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02840B10
		Ram Offset 0x182841d10
		Virtual Method Slot: 65535

	Method: TeleportToDestination:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02840780
		Ram Offset 0x182841980
		Virtual Method Slot: 65535

	Method: Flee:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0283F270
		Ram Offset 0x182840470
		Virtual Method Slot: 65535

	Method: CombatTransition:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0283EE90
		Ram Offset 0x182840090
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02841580
		Ram Offset 0x182842780
		Virtual Method Slot: 65535
