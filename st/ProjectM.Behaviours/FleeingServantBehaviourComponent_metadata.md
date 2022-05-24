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
		File Offset 0x01041840
		Ram Offset 0x181042440
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01043280
		Ram Offset 0x181043e80
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01042B10
		Ram Offset 0x181043710
		Virtual Method Slot: 65535

	Method: WalkToDestination:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x010438E0
		Ram Offset 0x1810444e0
		Virtual Method Slot: 65535

	Method: TeleportToDestination:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01043550
		Ram Offset 0x181044150
		Virtual Method Slot: 65535

	Method: Flee:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01042040
		Ram Offset 0x181042c40
		Virtual Method Slot: 65535

	Method: CombatTransition:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01041C60
		Ram Offset 0x181042860
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01044350
		Ram Offset 0x181044f50
		Virtual Method Slot: 65535
