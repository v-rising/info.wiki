Type: ProjectM.SpellMovement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: StartPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TargetPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: CurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CurveXLoops
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: XScale
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: CurveY
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x28
		Has Default: False

	Field: YScale
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CurveId
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: SetRotationEveryFrame
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False
