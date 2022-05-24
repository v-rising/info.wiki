Type: ProjectM.TargetDirection:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CanRotate
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CurrentCanRotate
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PlayerControlsRotation
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: DefaultRotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Direction
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x14
		Has Default: False

	Field: AimDirection
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ForcedDirection
		Type: ProjectM.ModifiableFloat3
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: RotateTowardsMouse
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ForceRotateTowardsMovement
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x4C
		Has Default: False
