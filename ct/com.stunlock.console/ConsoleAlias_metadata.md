Type: Engine.Console.ConsoleAlias:
	Base Class: 
		System.Object

	Interfaces:

	Field: Alias
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Commands
		Type: System.String[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FullCommandString
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A1F80
		Ram Offset 0x1840a3180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alias
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fullCommandString
			Type: System.String
			Default Value: 
	Method: SplitCommandString:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x040A1D80
		Ram Offset 0x1840a2f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullCommandString
			Type: System.String
			Default Value: 