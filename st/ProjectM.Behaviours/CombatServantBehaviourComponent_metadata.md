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
		File Offset 0x01036890
		Ram Offset 0x181037490
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01038250
		Ram Offset 0x181038e50
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01037AD0
		Ram Offset 0x1810386d0
		Virtual Method Slot: 65535

	Method: WalkToDestination:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x010388B0
		Ram Offset 0x1810394b0
		Virtual Method Slot: 65535

	Method: TeleportToDestination:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01038520
		Ram Offset 0x181039120
		Virtual Method Slot: 65535

	Method: Combat:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x010373B0
		Ram Offset 0x181037fb0
		Virtual Method Slot: 65535

	Method: CombatTransitionCheck:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01036E30
		Ram Offset 0x181037a30
		Virtual Method Slot: 65535

	Method: CombatTransition:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x010371C0
		Ram Offset 0x181037dc0
		Virtual Method Slot: 65535

	Method: HealthRegAndDecay:
		Accessibility: Assembly
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01037570
		Ram Offset 0x181038170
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01039330
		Ram Offset 0x181039f30
		Virtual Method Slot: 65535
