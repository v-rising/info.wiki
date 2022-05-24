Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:
		ProjectM.IOnGameplayEvent

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt/Server

	Field: FilterByEntityCategory
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TargetMainCategory
		Type: ProjectM.MainEntityCategory
		Offset in Defining Type: 0x19
		Has Default: False

	Field: GameplayEventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FilterByUnitCategory
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TargetUnitCategory
		Type: ProjectM.UnitCategory
		Offset in Defining Type: 0x31
		Has Default: False

	Method: get_EventIds:
		Accessibility: Public
		Return Type: ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray
		File Offset 0x00D3FE10
		Ram Offset 0x180d40a10
		Virtual Method Slot: 8

	Method: AddEventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D3FD30
		Ram Offset 0x180d40930
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventId
			Type: ProjectM.GameplayEventId_Editor
			Default Value: 
	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3FD50
		Ram Offset 0x180d40950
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
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
