Type: ProjectM.ForcePositionData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: AbilityCastStartTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AbilityDuration
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: MovementLength
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: CurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CurveY
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PositionRotation
		Type: System.Nullable`1<UnityEngine.Quaternion>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UseForcePosition
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: EvaluateCurves:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x029D5B80
		Ram Offset 0x1829d6d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 