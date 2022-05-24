Type: ProjectM.Mounter:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MountEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IsGalopping
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CanDestroyOnCollision
		Type: System.Boolean
		Offset in Defining Type: 0x9
		Has Default: False

	Field: Acceleration
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Deceleration
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WalkMaxSpeed
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: GallopMaxSpeed
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxSpeedReverse
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: DegallopSpeedThreshold
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DestroyOnCollisionSpeedThreshold
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: TurnRate
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MaxAimAngle
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: JumpFromCliffsMaxDot
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: JumpFromCliffsMinVelocity
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: TurnRatePerSpeedCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x50
		Has Default: False

	Field: FrictionCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x58
		Has Default: False

	Field: GallopMaxSpeedMultiplier
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x60
		Has Default: False
