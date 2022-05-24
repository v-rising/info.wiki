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
		File Offset 0x02845D00
		Ram Offset 0x182846f00
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02846330
		Ram Offset 0x182847530
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x028462F0
		Ram Offset 0x1828474f0
		Virtual Method Slot: 6

	Method: Combat:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02846140
		Ram Offset 0x182847340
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
		File Offset 0x02846600
		Ram Offset 0x182847800
		Virtual Method Slot: 65535
