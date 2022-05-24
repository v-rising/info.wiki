Type: Engine.Console.PublicInterface.ConsoleCommandHandler:
	Base Class: 
		System.Object

	Interfaces:

	Field: FullCommands
		Type: System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CategoryDescriptions
		Type: System.Collections.Generic.Dictionary`2<System.String,System.String>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02865F20
		Ram Offset 0x182866b20
		Virtual Method Slot: 65535

	Method: RegisterCommand:
		Accessibility: Public
		Return Type: Engine.Console.DefaultConsoleCommand
		File Offset 0x02865940
		Ram Offset 0x182866540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: commandDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: commandDelegate
			Type: System.Action
			Default Value: 
	Method: RegisterCommand:
		Accessibility: Public
		Return Type: Engine.Console.DefaultConsoleCommand
		File Offset 0x02865880
		Ram Offset 0x182866480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: commandDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: commandDelegate
			Type: System.Delegate
			Default Value: 
	Method: GetCommand:
		Accessibility: Public
		Return Type: Engine.Console.DefaultConsoleCommand
		File Offset 0x02865680
		Ram Offset 0x182866280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: commandDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: commandDelegate
			Type: System.Delegate
			Default Value: 
	Method: GetCommand:
		Accessibility: Public
		Return Type: Engine.Console.DefaultConsoleCommand
		File Offset 0x02865700
		Ram Offset 0x182866300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: commandDescription
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: commandDelegate
			Type: System.Action
			Default Value: 
	Method: RegisterCommand:
		Accessibility: Public
		Return Type: ConsoleCommandType
		File Offset 0x00F43460
		Ram Offset 0x180f44060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: ConsoleCommandType
			Default Value: 
	Method: RemoveCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02865A00
		Ram Offset 0x182866600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
	Method: RemoveCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02865A70
		Ram Offset 0x182866670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: TryCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02865B60
		Ram Offset 0x182866760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: showInConsole
			Type: System.Boolean
			Default Value: True
	Method: ParseCommandString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02865780
		Ram Offset 0x182866380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: commandString
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: argumentString
			Type: System.String
			Default Value: 
	Method: ClearConsole:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02865530
		Ram Offset 0x182866130
		Virtual Method Slot: 65535

	Method: TryFindCommand:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02865E80
		Ram Offset 0x182866a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: remainingArgumentString
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: command
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: TryFindCommandByName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02865E00
		Ram Offset 0x182866a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: command
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: SetCommandCategoryDescription:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02865AE0
		Ram Offset 0x1828666e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 