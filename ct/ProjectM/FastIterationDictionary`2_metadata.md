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
		File Offset 0x016D8F10
		Ram Offset 0x1816da110
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x016D8E00
		Ram Offset 0x1816da000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: TryGetIndex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x016D8DD0
		Ram Offset 0x1816d9fd0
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
		File Offset 0x016D8720
		Ram Offset 0x1816d9920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x016D8190
		Ram Offset 0x1816d9390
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
		File Offset 0x016D8B60
		Ram Offset 0x1816d9d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x016D8530
		Ram Offset 0x1816d9730
		Virtual Method Slot: 65535

	Method: GrowArraysIfNeeded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x016D87D0
		Ram Offset 0x1816d99d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 