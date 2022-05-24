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
		File Offset 0x00EA2F80
		Ram Offset 0x180ea4180
		Virtual Method Slot: 65535

	Method: set_EnableKeybindingUpdates:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0102BAF0
		Ram Offset 0x18102ccf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsVisible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C81A50
		Ram Offset 0x180c82c50
		Virtual Method Slot: 65535

	Method: set_IsVisible:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B58D0
		Ram Offset 0x1840b6ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: add_ConsoleVisibilityChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B5BB0
		Ram Offset 0x1840b6db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: remove_ConsoleVisibilityChanged:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B5CF0
		Ram Offset 0x1840b6ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action
			Default Value: 
	Method: add_OnConsoleLineWritten:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B5C50
		Ram Offset 0x1840b6e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
			Default Value: 
	Method: remove_OnConsoleLineWritten:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B5D90
		Ram Offset 0x1840b6f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040B5AE0
		Ram Offset 0x1840b6ce0
		Virtual Method Slot: 65535

	Method: InitializeDefaultColors:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B5110
		Ram Offset 0x1840b6310
		Virtual Method Slot: 65535

	Method: TryCreateKeybinding:
		Accessibility: Assembly
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x040B5960
		Ram Offset 0x1840b6b60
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
		File Offset 0x040B5540
		Ram Offset 0x1840b6740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: consoleUI
			Type: Engine.Console.IConsoleUI
			Default Value: 
	Method: RegisterConsoleColor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040B54A0
		Ram Offset 0x1840b66a0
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
		File Offset 0x040B53D0
		Ram Offset 0x1840b65d0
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
		File Offset 0x040B5050
		Ram Offset 0x1840b6250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: colorID
			Type: System.Char
			Default Value: 
	Method: ClearConsole:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x040B4CB0
		Ram Offset 0x1840b5eb0
		Virtual Method Slot: 65535

	Method: FormatText:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>
		File Offset 0x040B4D60
		Ram Offset 0x1840b5f60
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
		File Offset 0x040B5A20
		Ram Offset 0x1840b6c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: SetVisibility:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040B58D0
		Ram Offset 0x1840b6ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: visible
			Type: System.Boolean
			Default Value: 