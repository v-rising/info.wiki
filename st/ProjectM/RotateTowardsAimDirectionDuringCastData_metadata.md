Type: ProjectM.RotateTowardsAimDirectionDuringCastData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: UseManualDuration
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ManualDuration
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ExcludePostCastDuration
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0xC
		Has Default: False

	Field: MinDegrees
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: MaxDegrees
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Clockwise
		Type: ProjectM.RotateDirectionType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: TargetRotationCanChangeDuringCast
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RotationAngle
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False
