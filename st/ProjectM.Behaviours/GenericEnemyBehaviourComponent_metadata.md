Type: ProjectM.GenericEnemyBehaviourComponent:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeComponent

	Interfaces:

	Field: RegenerateHealthPercentage
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RegenerateHealthFrequency
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxWanderDistanceFromHome
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinIdleChillTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MaxIdleChillTime
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LeaveCombatDelay_NoAggro
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: AlertAllies
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Wallhack
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: RelocationSettings
		Type: ProjectM.RelocationSettingsAsset
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CastOptionsPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x40
		Has Default: False

	Method: BuildTree:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01048B00
		Ram Offset 0x181049700
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01049130
		Ram Offset 0x181049d30
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x010490F0
		Ram Offset 0x181049cf0
		Virtual Method Slot: 6

	Method: Combat:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01048F40
		Ram Offset 0x181049b40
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
		File Offset 0x01049400
		Ram Offset 0x18104a000
		Virtual Method Slot: 65535
