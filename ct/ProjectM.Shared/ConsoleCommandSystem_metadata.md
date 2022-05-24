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
		File Offset 0x02D274A0
		Ram Offset 0x182d286a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: Engine.Console.ConsoleCommand
			Default Value: 
	Method: RegisterCommand:
		Accessibility: Family
		Return Type: Engine.Console.DefaultConsoleCommand
		File Offset 0x02D27A80
		Ram Offset 0x182d28c80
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
		File Offset 0x02D27B80
		Ram Offset 0x182d28d80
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
		File Offset 0x026B7850
		Ram Offset 0x1826b8a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: command
			Type: ConsoleCommandType
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D275B0
		Ram Offset 0x182d287b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D27600
		Ram Offset 0x182d28800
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 15

	Method: OnUpdateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 18

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D277A0
		Ram Offset 0x182d289a0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D27C80
		Ram Offset 0x182d28e80
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
