Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_SpellPowerBonus:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_BloodBuff_Scholar_SpellPowerBonus/Server

	Field: MinSpellPowerIncrease
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxSpellPowerIncrease
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: SpellPowerModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3D4D0
		Ram Offset 0x180d3e0d0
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
