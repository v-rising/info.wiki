Type: ProjectM.ConsoleCommandSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _ConsoleCommands
		Type: System.Collections.Generic.List`1<Engine.Console.ConsoleCommand>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WasAllowed
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: AddCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C6820
		Ram Offset 0x1813c7420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: RegisterCommand:
		Accessibility: Family
		Return Type: Engine.Console.DefaultConsoleCommand
		File Offset 0x013C6E00
		Ram Offset 0x1813c7a00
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
		Accessibility: Family
		Return Type: Engine.Console.DefaultConsoleCommand
		File Offset 0x013C6F00
		Ram Offset 0x1813c7b00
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
	Method: RegisterCommand:
		Accessibility: Family
		Return Type: ConsoleCommandType
		File Offset 0x00F434E0
		Ram Offset 0x180f440e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: ConsoleCommandType
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C6930
		Ram Offset 0x1813c7530
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C6980
		Ram Offset 0x1813c7580
		Virtual Method Slot: 9

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 14

	Method: OnDestroyConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

	Method: OnUpdateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 16

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 17

	Method: Initialize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 18

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C6B20
		Ram Offset 0x1813c7720
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C7000
		Ram Offset 0x1813c7c00
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
