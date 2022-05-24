Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server

	Field: AgainstWhat
		Type: ProjectM.Gameplay.Scripting.ModifyDynamicCollisionTargets
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ModifyHardness
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Hardness
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ModifyPushStrengthMin
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: PushStrengthMin
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ModifyPushStrengthMax
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: PushStrengthMax
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250F450
		Ram Offset 0x182510650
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
