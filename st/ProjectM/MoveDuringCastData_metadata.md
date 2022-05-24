Type: ProjectM.MoveDuringCastData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ForceMoveType
		Type: ProjectM.ForceMoveDuringCastType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnlyForceMoveIfAnyMoveInput
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: UseManualDuration
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Field: ManualDuration
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ExcludePostCastDuration
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ForceMovementLength
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x14
		Has Default: False

	Field: CurveY
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: CurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ModelOffsetCurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ModelOffsetCurveY
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ModelOffsetCurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: MoveType
		Type: ProjectM.AbilityMoveType
		Offset in Defining Type: 0x44
		Has Default: False

	Field: IgnoreMovementImpair
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: IgnoreMovementSpeedChanges
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Method: EvaluateCurves:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x04CF7430
		Ram Offset 0x184cf8030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: EvaluateModelOffsetCurves:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x04CF74F0
		Ram Offset 0x184cf80f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 