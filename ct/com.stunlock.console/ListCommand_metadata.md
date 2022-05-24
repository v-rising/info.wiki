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
		File Offset 0x056CB310
		Ram Offset 0x1856cc510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collapseCategories
			Type: System.Boolean
			Default Value: 
	Method: ExecuteCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C9E80
		Ram Offset 0x1856cb080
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
		File Offset 0x056CAE90
		Ram Offset 0x1856cc090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: System.String
			Default Value: 
	Method: WriteCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CB130
		Ram Offset 0x1856cc330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: FindCategoryData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CAB00
		Ram Offset 0x1856cbd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: categoryCounter
			Type: System.Collections.Generic.Dictionary`2<System.String, System.Int32>
			Default Value: 
		Parameter 1:
			Name: categoryNames
			Type: System.Collections.Generic.Dictionary`2<System.String, System.String>
			Default Value: 