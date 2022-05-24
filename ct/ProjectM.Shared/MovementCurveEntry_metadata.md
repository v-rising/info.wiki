Type: ProjectM.MovementCurveEntry:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: SourceEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: StartTime
		Type: System.Double
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Scale
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Rotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x44
		Has Default: False

	Field: CurveY
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: CurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x54
		Has Default: False

	Field: LinearChange
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: RotationMode
		Type: ProjectM.MovementCurveRotationMode
		Offset in Defining Type: 0x68
		Has Default: False

	Field: IsDeterministic
		Type: System.Boolean
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: Id
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False
