Type: Engine.Console.Commands.ListCommand:
	Base Class: 
		Engine.Console.ConsoleCommand

	Interfaces:

	Field: _CollapseCategories
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE4C20
		Ram Offset 0x183de5820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collapseCategories
			Type: System.Boolean
			Default Value: 
	Method: ExecuteCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE3790
		Ram Offset 0x183de4390
		Virtual Method Slot: 9

		Parameter 0:
			Name: fullCommand
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: argumentString
			Type: System.String
			Default Value: 
	Method: WriteCategoryContents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE47A0
		Ram Offset 0x183de53a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: System.String
			Default Value: 
	Method: WriteCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE4A40
		Ram Offset 0x183de5640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: FindCategoryData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE4410
		Ram Offset 0x183de5010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: categoryCounter
			Type: System.Collections.Generic.Dictionary`2<System.String, System.Int32>
			Default Value: 
		Parameter 1:
			Name: categoryNames
			Type: System.Collections.Generic.Dictionary`2<System.String, System.String>
			Default Value: 