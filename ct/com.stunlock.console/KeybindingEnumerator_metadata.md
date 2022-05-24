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
		File Offset 0x056C9850
		Ram Offset 0x1856caa50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: profile
			Type: Engine.Console.ConsoleProfile
			Default Value: 
	Method: get_Current:
		Accessibility: Public
		Return Type: Engine.Console.GameEngineImplementation.IKeybinding
		File Offset 0x056C9810
		Ram Offset 0x1856caa10
		Virtual Method Slot: 4

	Method: MoveNext:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x056C9620
		Ram Offset 0x1856ca820
		Virtual Method Slot: 6

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x056C97B0
		Ram Offset 0x1856ca9b0
		Virtual Method Slot: 8

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

	Method: System.Collections.IEnumerator.get_Current:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x056C9810
		Ram Offset 0x1856caa10
		Virtual Method Slot: 7

	Method: GetEnumerator:
		Accessibility: Public
		Return Type: Engine.Console.KeybindingEnumerator
		File Offset 0x01BCB6D0
		Ram Offset 0x181bcc8d0
		Virtual Method Slot: 65535
