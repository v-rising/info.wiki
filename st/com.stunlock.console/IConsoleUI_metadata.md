Type: Engine.Console.IConsoleUI:
	Base Class: 
		

	Interfaces:

	Method: TryCreateKeybinding:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: scriptToRun
			Type: System.String
			Default Value: 
	Method: add_TryCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

		Parameter 0:
			Name: value
			Type: System.Action`2<System.String, System.Boolean>
			Default Value: 
	Method: remove_TryCommand:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 2

		Parameter 0:
			Name: value
			Type: System.Action`2<System.String, System.Boolean>
			Default Value: 
	Method: get_Visible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 3

	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: Hide:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

	Method: WriteFormattedConsoleLine:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

		Parameter 0:
			Name: text
			Type: System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>
			Default Value: 
	Method: ClearConsole:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7
