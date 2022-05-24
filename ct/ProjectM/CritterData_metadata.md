Type: ProjectM.CritterData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: EscapeSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SteppedOnSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: EscapePosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x8
		Has Default: False

	Field: State
		Type: ProjectM.CritterState
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Lifetime
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EscapeSpeed
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: IdleAnimationSpeed
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: OnAggroAnimationSpeed
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EscapeAnimationSpeed
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: OnAggroDuration
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TurnToEscapeDuration
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: AdditiveTurnFactor
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: FadeOutTime
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: CurrentAggroTime
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CurrentAliveTime
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: CurrentUpAngle
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SteppedOnSequenceDuration
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: StepCollisionSphereRadiusSq
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CanBeSteppedOn
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: EscapesByFlying
		Type: System.Boolean
		Offset in Defining Type: 0x55
		Has Default: False

	Field: IsTame
		Type: System.Boolean
		Offset in Defining Type: 0x56
		Has Default: False
