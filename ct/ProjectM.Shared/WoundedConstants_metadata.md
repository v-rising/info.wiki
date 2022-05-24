Type: ProjectM.WoundedConstants:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: HealthFactor
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: WoundedTriggerSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: WoundedSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TriggerKnockbackOnWounded
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: KnockbackPower
		Type: ProjectM.KnockbackPower
		Offset in Defining Type: 0x10
		Has Default: False

	Field: KnockbackDuration
		Type: System.Single
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: KnockbackRange
		Type: System.Single
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: WoundedKnockbackResistanceIndex
		Type: System.Int32
		Offset in Defining Type: 0xCC
		Has Default: False
