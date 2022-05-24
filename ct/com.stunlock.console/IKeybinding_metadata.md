Type: Engine.Console.GameEngineImplementation.IKeybinding:
	Base Class: 
		

	Interfaces:

	Method: get_ScriptToRun:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

	Method: get_KeybindingString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

	Method: KeyCombinationEquals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 2

		Parameter 0:
			Name: otherBinding
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 
	Method: add_OnExecuteKeybinding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 3

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>
			Default Value: 
	Method: remove_OnExecuteKeybinding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>
			Default Value: 