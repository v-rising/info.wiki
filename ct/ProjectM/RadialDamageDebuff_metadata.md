Type: ProjectM.RadialDamageDebuff:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: OuterDamagePerSecond
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OuterRadius
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: InnerDamagePerSecond
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: InnerRadius
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: DamageType
		Type: ProjectM.MainDamageType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DamageSum
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: DamageIncrements
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False
