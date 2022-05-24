Type: ProjectM.Gameplay.Scripting.Script_IgniteDebuff:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_IgniteDebuff/Server

	Field: TotalTicks
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Damage_TotalProcentualHealth_Vampire
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Damage_TotalProcentualHealth_Pve
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: StaticPveBonusDamage
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D41700
		Ram Offset 0x180d42300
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
