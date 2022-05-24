Type: ProjectM.Dash:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: StartPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: StartRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Range
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: StopOnMapCollision
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RotationMode
		Type: ProjectM.MovementCurveRotationMode
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: TileCollisionHitCount
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CurveId
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False
