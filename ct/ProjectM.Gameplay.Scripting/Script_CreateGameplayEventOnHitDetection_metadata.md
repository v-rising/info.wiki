Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:
		ProjectM.IOnGameplayEvent

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection/Server

	Field: TargetHitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TargetMainCategory
		Type: ProjectM.MainEntityCategory
		Offset in Defining Type: 0x19
		Has Default: False

	Field: TargetMaterialCategory
		Type: ProjectM.MaterialCategory
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: MultipleHits
		Type: System.Boolean
		Offset in Defining Type: 0x1B
		Has Default: False

	Field: GameplayEventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_EventIds:
		Accessibility: Public
		Return Type: ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray
		File Offset 0x025102D0
		Ram Offset 0x1825114d0
		Virtual Method Slot: 8

	Method: AddEventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025100C0
		Ram Offset 0x1825112c0
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventId
			Type: ProjectM.GameplayEventId_Editor
			Default Value: 
	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02510230
		Ram Offset 0x182511430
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
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
