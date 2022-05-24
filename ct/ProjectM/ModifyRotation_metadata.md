Type: ProjectM.ModifyRotation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Type
		Type: ProjectM.RotationModificationType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: UseZeroAsDefaultForCurveRotation
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ActiveTimeline
		Type: ProjectM.MinMaxValue
		Offset in Defining Type: 0x14
		Has Default: False

	Field: TargetDirectionType
		Type: ProjectM.TargetDirectionType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: PreviousTargetDirection
		Type: System.Nullable`1<UnityEngine.Vector3>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OffsetRotation
		Type: System.Nullable`1<UnityEngine.Vector3>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SnapToDirection
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False
