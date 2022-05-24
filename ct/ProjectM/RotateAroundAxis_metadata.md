Type: ProjectM.RotateAroundAxis:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CurveDuration
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Axis
		Type: ProjectM.Axis
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveData
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OriginalRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x404
		Has Default: False
