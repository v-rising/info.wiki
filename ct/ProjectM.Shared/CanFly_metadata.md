Type: ProjectM.CanFly:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: IsFlying
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FlyingHeight
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x4
		Has Default: False

	Field: HeightAboveObstacle
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ProximitySpeedModifier
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: LastValidPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x24
		Has Default: False

	Field: LastTargetHeight
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: VerticalSpeed
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: VerticalAcceleration
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False
