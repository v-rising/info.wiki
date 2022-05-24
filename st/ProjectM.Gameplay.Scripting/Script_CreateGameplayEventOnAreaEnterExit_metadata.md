Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit/Server

	Field: TargetHitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: AdditionalExitRadius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ExitOnDeath
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: OnEnterGameplayEventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OnExitGameplayEventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3FC00
		Ram Offset 0x180d40800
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
		File Offset 0x00D3FD10
		Ram Offset 0x180d40910
		Virtual Method Slot: 65535
