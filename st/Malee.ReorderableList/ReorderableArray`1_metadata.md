Type: Malee.ReorderableArray`1:
	Base Class: 
		System.Object

	Interfaces:
		System.ICloneable
		System.Collections.Generic.IList`1<T>
		System.Collections.Generic.ICollection`1<T>
		System.Collections.Generic.IEnumerable`1<T>
		System.Collections.IEnumerable

	Field: array
		Type: System.Collections.Generic.List`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A1D70
		Ram Offset 0x1849a2970
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A1DA0
		Ram Offset 0x1849a29a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x049A1EE0
		Ram Offset 0x1849a2ae0
		Virtual Method Slot: 5

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A2040
		Ram Offset 0x1849a2c40
		Virtual Method Slot: 6

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0267B060
		Ram Offset 0x18267bc60
		Virtual Method Slot: 65535

	Method: get_IsReadOnly:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 11

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0267B060
		Ram Offset 0x18267bc60
		Virtual Method Slot: 10

	Method: Clone:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x049A1490
		Ram Offset 0x1849a2090
		Virtual Method Slot: 4

	Method: CopyFrom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A1630
		Ram Offset 0x1849a2230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.IEnumerable`1<T>
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004C2B70
		Ram Offset 0x1804c3770
		Virtual Method Slot: 14

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: IndexOf:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x049A19D0
		Ram Offset 0x1849a25d0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: Insert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A1B30
		Ram Offset 0x1849a2730
		Virtual Method Slot: 8

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: item
			Type: T
			Default Value: 
	Method: RemoveAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A1BB0
		Ram Offset 0x1849a27b0
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A1350
		Ram Offset 0x1849a1f50
		Virtual Method Slot: 12

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: AddRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A12D0
		Ram Offset 0x1849a1ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: items
			Type: System.Collections.Generic.IEnumerable`1<T>
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A1460
		Ram Offset 0x1849a2060
		Virtual Method Slot: 13

	Method: CopyTo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049A16A0
		Ram Offset 0x1849a22a0
		Virtual Method Slot: 15

		Parameter 0:
			Name: array
			Type: T[]
			Default Value: 
		Parameter 1:
			Name: arrayIndex
			Type: System.Int32
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049A1C30
		Ram Offset 0x1849a2830
		Virtual Method Slot: 16

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: ToArray:
		Accessibility: Public
		Return Type: T[]
		File Offset 0x049A1D40
		Ram Offset 0x1849a2940
		Virtual Method Slot: 65535

	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<T>
		File Offset 0x049A1750
		Ram Offset 0x1849a2350
		Virtual Method Slot: 17

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x049A1750
		Ram Offset 0x1849a2350
		Virtual Method Slot: 18
