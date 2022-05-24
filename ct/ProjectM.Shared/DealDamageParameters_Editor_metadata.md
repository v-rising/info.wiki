Type: ProjectM.DealDamageParameters_Editor:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: MainFactor
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MainType
		Type: ProjectM.MainDamageType
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ResourceFactor
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ResourceModifier
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SiegeFactor
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MaterialModifiers
		Type: ProjectM.DamageModifierSettings
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RawDamageValue
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RawDamagePercent
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ShowSCT
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IsDoT
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: IgnoreCC
		Type: System.Boolean
		Offset in Defining Type: 0x2A
		Has Default: False

	Field: CauseDurabilityLoss
		Type: System.Boolean
		Offset in Defining Type: 0x2B
		Has Default: False

	Field: PrimaryAttack
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.DealDamageParameters
		File Offset 0x02D32670
		Ram Offset 0x182d33870
		Virtual Method Slot: 65535
