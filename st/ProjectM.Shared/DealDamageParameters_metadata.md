Type: ProjectM.DealDamageParameters:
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
		Type: ProjectM.EntityTypeModifiers
		Offset in Defining Type: 0x14
		Has Default: False

	Field: RawDamageValue
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: RawDamagePercent
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: DealDamageFlags
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Method: HasFlag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013D1BD0
		Ram Offset 0x1813d27d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.DealDamageFlag
			Default Value: 