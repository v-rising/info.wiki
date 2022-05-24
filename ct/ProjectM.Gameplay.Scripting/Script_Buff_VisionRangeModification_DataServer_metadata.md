Type: ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: VisionModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: VisionCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OldRange
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: MinRange
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False
