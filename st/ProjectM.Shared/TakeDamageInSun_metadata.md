Type: ProjectM.TakeDamageInSun:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Debuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ChargeValue
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: CooldownValue
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SunDamageDisabled
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SunChargeUpTime
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ImmuneToSun
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: AlwaysInSun
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SunCooldownTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: NextTickTime
		Type: System.Double
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ChargeUpSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ChargeUpSunbeamSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ChargeUpSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ChargeUpSunbeamSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CooldownSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x48
		Has Default: False

	Field: CooldownSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: SunIntensity
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: IsInSun
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False
