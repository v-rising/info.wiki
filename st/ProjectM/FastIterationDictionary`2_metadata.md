Type: ProjectM.Presentation.Trails.FastIterationDictionary`2:
	Base Class: 
		System.Object

	Interfaces:

	Field: Values
		Type: TValue[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _IndexToKey
		Type: TKey[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _KeyToIndex
		Type: System.Collections.Generic.Dictionary`2<TKey,System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F43BC0
		Ram Offset 0x184f447c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F43AB0
		Ram Offset 0x184f446b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: TryGetIndex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F43A80
		Ram Offset 0x184f44680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x04F433D0
		Ram Offset 0x184f43fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F42E40
		Ram Offset 0x184f43a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F43810
		Ram Offset 0x184f44410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F431E0
		Ram Offset 0x184f43de0
		Virtual Method Slot: 65535

	Method: GrowArraysIfNeeded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F43480
		Ram Offset 0x184f44080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 