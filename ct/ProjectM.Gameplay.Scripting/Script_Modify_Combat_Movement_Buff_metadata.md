Type: ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff/Server

	Field: MovePattern
		Type: ProjectM.AiMovePattern
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MinDistance
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: GoalDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GoalDistanceOuter
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02512120
		Ram Offset 0x182513320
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
