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
		File Offset 0x040A29E0
		Ram Offset 0x1840a3be0
		Virtual Method Slot: 65535

	Method: RegisterCommand:
		Accessibility: Public
		Return Type: Engine.Console.DefaultConsoleCommand
		File Offset 0x040A2400
		Ram Offset 0x1840a3600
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
		File Offset 0x040A2340
		Ram Offset 0x1840a3540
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
		File Offset 0x040A2140
		Ram Offset 0x1840a3340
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
		File Offset 0x040A21C0
		Ram Offset 0x1840a33c0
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
		File Offset 0x026B77D0
		Ram Offset 0x1826b89d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: ConsoleCommandType
			Default Value: 
	Method: RemoveCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A24C0
		Ram Offset 0x1840a36c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: System.String
			Default Value: 
	Method: RemoveCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A2530
		Ram Offset 0x1840a3730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: TryCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040A2620
		Ram Offset 0x1840a3820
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
		File Offset 0x040A2240
		Ram Offset 0x1840a3440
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
		File Offset 0x040A1FF0
		Ram Offset 0x1840a31f0
		Virtual Method Slot: 65535

	Method: TryFindCommand:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x040A2940
		Ram Offset 0x1840a3b40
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
		File Offset 0x040A28C0
		Ram Offset 0x1840a3ac0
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
		File Offset 0x040A25A0
		Ram Offset 0x1840a37a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 