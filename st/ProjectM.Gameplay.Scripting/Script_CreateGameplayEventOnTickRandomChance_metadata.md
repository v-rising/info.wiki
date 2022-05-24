Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance/Server

	Field: EventTriggerChance
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EventTriggerChanceIncreasePerTry
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: GameplayEventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D40070
		Ram Offset 0x180d40c70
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D40120
		Ram Offset 0x180d40d20
		Virtual Method Slot: 65535
