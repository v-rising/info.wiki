Type: ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead/Server

	Field: HealthPerSpellPower
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PhysicalPowerPerSpellPower
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: UnitType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D457F0
		Ram Offset 0x180d463f0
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
		File Offset 0x00D45890
		Ram Offset 0x180d46490
		Virtual Method Slot: 65535
