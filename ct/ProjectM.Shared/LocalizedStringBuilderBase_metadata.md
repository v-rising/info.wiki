Type: ProjectM.UI.LocalizedStringBuilderBase:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Key
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ParameterIndex
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ParameterCount
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Build:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedString
		File Offset 0x0258BBE0
		Ram Offset 0x18258cde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 