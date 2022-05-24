Type: Engine.Console.KeybindingEnumerator:
	Base Class: 
		System.ValueType

	Interfaces:
		System.Collections.Generic.IEnumerator`1<Engine.Console.GameEngineImplementation.IKeybinding>
		System.Collections.IEnumerator
		System.IDisposable

	Field: _ConsoleProfile
		Type: Engine.Console.ConsoleProfile
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _CurrentEnumerator
		Type: System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _LoopingTempBindings
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03DE3160
		Ram Offset 0x183de3d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: profile
			Type: Engine.Console.ConsoleProfile
			Default Value: 
	Method: get_Current:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x03DE3120
		Ram Offset 0x183de3d20
		Virtual Method Slot: 4

	Method: MoveNext:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03DE2F30
		Ram Offset 0x183de3b30
		Virtual Method Slot: 6

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03DE30C0
		Ram Offset 0x183de3cc0
		Virtual Method Slot: 8

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

	Method: System.Collections.IEnumerator.get_Current:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x03DE3120
		Ram Offset 0x183de3d20
		Virtual Method Slot: 7

	Method: GetEnumerator:
		Accessibility: Public
		Return Type: Engine.Console.KeybindingEnumerator
		File Offset 0x01D5CE70
		Ram Offset 0x181d5da70
		Virtual Method Slot: 65535
