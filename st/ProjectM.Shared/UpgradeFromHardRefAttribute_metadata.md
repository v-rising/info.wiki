Type: ProjectM.UpgradeFromHardRefAttribute:
	Base Class: 
		System.Attribute

	Interfaces:

	Field: HardRefField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: FromSubPropertyPath
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ToSubPropertyPath
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE6550
		Ram Offset 0x180fe7150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hardRefField
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fromSubPropertyPath
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: toSubPropertyPath
			Type: System.String
			Default Value: 