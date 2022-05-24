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
		File Offset 0x0286E8F0
		Ram Offset 0x18286f4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifier
			Type: Engine.Console.Unity.ConsoleKeybinding_Unity/KeyModifiers
			Default Value: 
	Method: IsModifier:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0286EA00
		Ram Offset 0x18286f600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: TryCreateKeybinding:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x0286EBE0
		Ram Offset 0x18286f7e0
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
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 4

	Method: set_ScriptToRun:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_KeybindingString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 5

	Method: set_KeybindingString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: add_OnExecuteKeybinding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286F430
		Ram Offset 0x182870030
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>
			Default Value: 
	Method: remove_OnExecuteKeybinding:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286F4D0
		Ram Offset 0x1828700d0
		Virtual Method Slot: 8

		Parameter 0:
			Name: value
			Type: System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0286F2A0
		Ram Offset 0x18286fea0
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
		File Offset 0x0286E650
		Ram Offset 0x18286f250
		Virtual Method Slot: 65535

	Method: KeyCombinationEquals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0286EB10
		Ram Offset 0x18286f710
		Virtual Method Slot: 6

		Parameter 0:
			Name: otherBinding
			Type: Engine.Console.GameEngineImplementation.IKeybinding
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0286F0E0
		Ram Offset 0x18286fce0
		Virtual Method Slot: 65535
