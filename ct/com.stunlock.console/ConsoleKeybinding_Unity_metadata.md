Type: Engine.Console.Unity.ConsoleKeybinding_Unity:
	Base Class: 
		System.Object

	Interfaces:
		Engine.Console.GameEngineImplementation.IKeybinding

	Nested Types:
		Engine.Console.Unity.ConsoleKeybinding_Unity/KeyModifiers

	Static Field: NoneKeys
		Type: UnityEngine.KeyCode[]
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ShiftKeys
		Type: UnityEngine.KeyCode[]
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: AltKeys
		Type: UnityEngine.KeyCode[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Key
		Type: UnityEngine.KeyCode
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Modifier
		Type: Engine.Console.Unity.ConsoleKeybinding_Unity/KeyModifiers
		Offset in Defining Type: 0x14
		Has Default: False

	Static Field: ControlKeys
		Type: UnityEngine.KeyCode[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <ScriptToRun>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <KeybindingString>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OnExecuteKeybinding
		Type: System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetKeysForModifier:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<UnityEngine.KeyCode>
		File Offset 0x040AB3B0
		Ram Offset 0x1840ac5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifier
			Type: Engine.Console.Unity.ConsoleKeybinding_Unity/KeyModifiers
			Default Value: 
	Method: IsModifier:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x040AB4C0
		Ram Offset 0x1840ac6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: TryCreateKeybinding:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x040AB6A0
		Ram Offset 0x1840ac8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keybindingString
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: scriptToRun
			Type: System.String
			Default Value: 
	Method: get_ScriptToRun:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 4

	Method: set_ScriptToRun:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_KeybindingString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 5

	Method: set_KeybindingString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: add_OnExecuteKeybinding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040ABEF0
		Ram Offset 0x1840ad0f0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>
			Default Value: 
	Method: remove_OnExecuteKeybinding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040ABF90
		Ram Offset 0x1840ad190
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040ABD60
		Ram Offset 0x1840acf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifier
			Type: Engine.Console.Unity.ConsoleKeybinding_Unity/KeyModifiers
			Default Value: 
		Parameter 1:
			Name: key
			Type: UnityEngine.KeyCode
			Default Value: 
		Parameter 2:
			Name: scriptToRun
			Type: System.String
			Default Value: 
	Method: CheckIfPressed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x040AB110
		Ram Offset 0x1840ac310
		Virtual Method Slot: 65535

	Method: KeyCombinationEquals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x040AB5D0
		Ram Offset 0x1840ac7d0
		Virtual Method Slot: 6

		Parameter 0:
			Name: otherBinding
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x040ABBA0
		Ram Offset 0x1840acda0
		Virtual Method Slot: 65535
