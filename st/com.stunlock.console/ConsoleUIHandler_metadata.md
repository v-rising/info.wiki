Type: Engine.Console.PublicInterface.ConsoleUIHandler:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate

	Field: _UI
		Type: Engine.Console.IConsoleUI
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _WrittenText
		Type: System.Collections.Generic.List`1<System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _IsVisible
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _EnableKeybindingUpdates
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: _ConsoleColors
		Type: System.Collections.Generic.Dictionary`2<System.Char,Engine.Console.GameEngineImplementation.StunConsoleColor>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ConsoleVisibilityChanged
		Type: System.Action
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OnConsoleLineWritten
		Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_EnableKeybindingUpdates:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02540D60
		Ram Offset 0x182541960
		Virtual Method Slot: 65535

	Method: set_EnableKeybindingUpdates:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879370
		Ram Offset 0x182879f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsVisible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB6D80
		Ram Offset 0x180db7980
		Virtual Method Slot: 65535

	Method: set_IsVisible:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02878E10
		Ram Offset 0x182879a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: add_ConsoleVisibilityChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028790F0
		Ram Offset 0x182879cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: remove_ConsoleVisibilityChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879230
		Ram Offset 0x182879e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: add_OnConsoleLineWritten:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879190
		Ram Offset 0x182879d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
			Default Value: 
	Method: remove_OnConsoleLineWritten:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028792D0
		Ram Offset 0x182879ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02879020
		Ram Offset 0x182879c20
		Virtual Method Slot: 65535

	Method: InitializeDefaultColors:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02878650
		Ram Offset 0x182879250
		Virtual Method Slot: 65535

	Method: TryCreateKeybinding:
		Accessibility: Assembly
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x02878EA0
		Ram Offset 0x182879aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: scriptToRun
			Type: System.String
			Default Value: 
	Method: RegisterUI:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02878A80
		Ram Offset 0x182879680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: consoleUI
			Type: Engine.Console.IConsoleUI
			Default Value: 
	Method: RegisterConsoleColor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028789E0
		Ram Offset 0x1828795e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: colorID
			Type: System.Char
			Default Value: 
		Parameter 1:
			Name: hexColorRGBA
			Type: System.String
			Default Value: 
	Method: RegisterConsoleColor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02878910
		Ram Offset 0x182879510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: colorID
			Type: System.Char
			Default Value: 
		Parameter 1:
			Name: r
			Type: System.Byte
			Default Value: 
		Parameter 2:
			Name: g
			Type: System.Byte
			Default Value: 
		Parameter 3:
			Name: b
			Type: System.Byte
			Default Value: 
		Parameter 4:
			Name: a
			Type: System.Byte
			Default Value: 
	Method: GetConsoleColor:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.StunConsoleColor
		File Offset 0x02878590
		Ram Offset 0x182879190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: colorID
			Type: System.Char
			Default Value: 
	Method: ClearConsole:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028781F0
		Ram Offset 0x182878df0
		Virtual Method Slot: 65535

	Method: FormatText:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>
		File Offset 0x028782A0
		Ram Offset 0x182878ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: unformatted
			Type: System.String
			Default Value: 
	Method: Write:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02878F60
		Ram Offset 0x182879b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: SetVisibility:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02878E10
		Ram Offset 0x182879a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: visible
			Type: System.Boolean
			Default Value: 