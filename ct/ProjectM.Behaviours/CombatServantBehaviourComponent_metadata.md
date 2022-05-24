Type: ProjectM.CombatServantBehaviourComponent:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeComponent

	Interfaces:

	Static Field: MIN_DESTINATION_WAIT_TIME
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: MAX_DESTINATION_WAIT_TIME
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 15

	Field: GenericEnemyBehaviour
		Type: ProjectM.GenericEnemyBehaviourComponent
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

	Method: BuildTree:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02833B20
		Ram Offset 0x182834d20
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x028354E0
		Ram Offset 0x1828366e0
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02834D60
		Ram Offset 0x182835f60
		Virtual Method Slot: 65535

	Method: WalkToDestination:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02835B40
		Ram Offset 0x182836d40
		Virtual Method Slot: 65535

	Method: TeleportToDestination:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x028357B0
		Ram Offset 0x1828369b0
		Virtual Method Slot: 65535

	Method: Combat:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02834640
		Ram Offset 0x182835840
		Virtual Method Slot: 65535

	Method: CombatTransitionCheck:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x028340C0
		Ram Offset 0x1828352c0
		Virtual Method Slot: 65535

	Method: CombatTransition:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02834450
		Ram Offset 0x182835650
		Virtual Method Slot: 65535

	Method: HealthRegAndDecay:
		Accessibility: Assembly
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02834800
		Ram Offset 0x182835a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: healthFrequency
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: decayFrequency
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: decayDamagePercentage
			Type: System.Single
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028365C0
		Ram Offset 0x1828377c0
		Virtual Method Slot: 65535
