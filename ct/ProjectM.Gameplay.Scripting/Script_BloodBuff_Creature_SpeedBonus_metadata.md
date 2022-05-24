Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Creature_SpeedBonus:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_BloodBuff_Creature_SpeedBonus/Server

	Field: MinMovementSpeedIncrease
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxMovementSpeedIncrease
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250C3B0
		Ram Offset 0x18250d5b0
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
