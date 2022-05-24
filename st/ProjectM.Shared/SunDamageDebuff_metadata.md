Type: ProjectM.SunDamageDebuff:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CooldownTime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: DamageFactorPerTick
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: TickRate
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ActiveSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ActiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x10
		Has Default: False
