Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnGameplayEvent:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnGameplayEvent/Server
		ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnGameplayEvent/Client

	Field: ProjectileComponent
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ProjectileComponentAlternate
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Angle
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: RandomOffset
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: IndividualRandom
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: UseOwnerAimDirection
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3AD40
		Ram Offset 0x180d3b940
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
		File Offset 0x00D3AED0
		Ram Offset 0x180d3bad0
		Virtual Method Slot: 65535
