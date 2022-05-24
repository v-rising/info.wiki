Type: ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server

	Field: From
		Type: ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro_Target
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Towards
		Type: ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro_Target
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250F080
		Ram Offset 0x182510280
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
		File Offset 0x0250F120
		Ram Offset 0x182510320
		Virtual Method Slot: 65535
