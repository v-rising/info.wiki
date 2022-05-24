Type: ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification/Server

	Field: VisionCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MinRange
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250FB30
		Ram Offset 0x182510d30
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
		File Offset 0x0250FBD0
		Ram Offset 0x182510dd0
		Virtual Method Slot: 65535
