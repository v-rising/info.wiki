Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds/Server

	Field: BuffPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HealthFactor1
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HealthFactor2
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: HealthFactor3
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3B600
		Ram Offset 0x180d3c200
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
