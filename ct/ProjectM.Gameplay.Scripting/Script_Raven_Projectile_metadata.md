Type: ProjectM.Gameplay.Scripting.Script_Raven_Projectile:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Raven_Projectile/Server

	Field: SpellDamage
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Ticks
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02512D80
		Ram Offset 0x182513f80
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
		File Offset 0x02512E10
		Ram Offset 0x182514010
		Virtual Method Slot: 65535
