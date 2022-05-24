Type: ProjectM.Gameplay.Scripting.Script_SpiderCocoon:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Server
		ProjectM.Gameplay.Scripting.Script_SpiderCocoon/Client

	Field: SpawnChance
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SpawnList
		Type: System.Collections.Generic.List`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: IsProximityActivated
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IsProximityActivatedChance
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ProximityRadius
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ProximityActivationTime
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: LifetimeBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ActivatedSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D44500
		Ram Offset 0x180d45100
		Virtual Method Slot: 7

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D44780
		Ram Offset 0x180d45380
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
