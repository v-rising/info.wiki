Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeRechargeOnGameplayEvent:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_AbilityChargeRechargeOnGameplayEvent/Server

	Field: AbilitySlot
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Type
		Type: ProjectM.Gameplay.Scripting.RechargeType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250AF60
		Ram Offset 0x18250c160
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
