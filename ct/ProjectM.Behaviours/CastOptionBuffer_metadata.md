Type: ProjectM.Behaviours.CastOptionBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: AbilityIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Probability
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Range
		Type: ProjectM.Behaviours.CastOptionRange
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Cooldown
		Type: ProjectM.Behaviours.CastOptionCooldown
		Offset in Defining Type: 0x10
		Has Default: False

	Field: AggroFilter
		Type: ProjectM.Behaviours.CastOptionAggroFilter
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AngleRequirement
		Type: ProjectM.Behaviours.CastOptionAngleRequirement
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: IgnoreCooldown
		Type: ProjectM.Behaviours.CastOptionIgnoreCooldown
		Offset in Defining Type: 0x20
		Has Default: False

	Field: InterruptOnTargetDeath
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: IgnoreLineOfSight
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Field: ConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: GroupConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: SuccessDelay
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TieBreaker
		Type: ProjectM.Behaviours.CastOptionTieBreaker
		Offset in Defining Type: 0x38
		Has Default: False
