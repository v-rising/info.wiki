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
		File Offset 0x028654C0
		Ram Offset 0x1828660c0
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
		File Offset 0x028652C0
		Ram Offset 0x182865ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullCommandString
			Type: System.String
			Default Value: 