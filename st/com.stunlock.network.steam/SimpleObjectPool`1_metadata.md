Type: Stunlock.Network.Steam.SimpleObjectPool`1:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: _Cache
		Type: System.Collections.Generic.Stack`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _New
		Type: System.Func`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Clear
		Type: System.Action`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CD4DB0
		Ram Offset 0x184cd59b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newObj
			Type: System.Func`1<T>
			Default Value: 
		Parameter 2:
			Name: clearObj
			Type: System.Action`1<T>
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CD4810
		Ram Offset 0x184cd5410
		Virtual Method Slot: 4
