Type: ProjectM.Gameplay.Scripting.Script_AbilityThrowMultipleWithSpreadOnTick:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_AbilityThrowMultipleWithSpreadOnTick/Server
		ProjectM.Gameplay.Scripting.Script_AbilityThrowMultipleWithSpreadOnTick/Client

	Field: ThrowComponent
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RandomHitRadius
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3B090
		Ram Offset 0x180d3bc90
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
		File Offset 0x00D3B180
		Ram Offset 0x180d3bd80
		Virtual Method Slot: 65535
