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
		File Offset 0x01C5F680
		Ram Offset 0x181c60880
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5F6B0
		Ram Offset 0x181c608b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x01C5F820
		Ram Offset 0x181c60a20
		Virtual Method Slot: 5

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5F980
		Ram Offset 0x181c60b80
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
		File Offset 0x01C5F7A0
		Ram Offset 0x181c609a0
		Virtual Method Slot: 65535

	Method: get_IsReadOnly:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 11

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C5F7A0
		Ram Offset 0x181c609a0
		Virtual Method Slot: 10

	Method: Clone:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x01C5EDA0
		Ram Offset 0x181c5ffa0
		Virtual Method Slot: 4

	Method: CopyFrom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5EF40
		Ram Offset 0x181c60140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.IEnumerable`1<T>
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x017F9490
		Ram Offset 0x1817fa690
		Virtual Method Slot: 14

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: IndexOf:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C5F2E0
		Ram Offset 0x181c604e0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: Insert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5F440
		Ram Offset 0x181c60640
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
		File Offset 0x01C5F4C0
		Ram Offset 0x181c606c0
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5EC60
		Ram Offset 0x181c5fe60
		Virtual Method Slot: 12

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: AddRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5EBE0
		Ram Offset 0x181c5fde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: items
			Type: System.Collections.Generic.IEnumerable`1<T>
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5ED70
		Ram Offset 0x181c5ff70
		Virtual Method Slot: 13

	Method: CopyTo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C5EFB0
		Ram Offset 0x181c601b0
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
		File Offset 0x01C5F540
		Ram Offset 0x181c60740
		Virtual Method Slot: 16

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: ToArray:
		Accessibility: Public
		Return Type: T[]
		File Offset 0x01C5F650
		Ram Offset 0x181c60850
		Virtual Method Slot: 65535

	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<T>
		File Offset 0x01C5F060
		Ram Offset 0x181c60260
		Virtual Method Slot: 17

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x01C5F060
		Ram Offset 0x181c60260
		Virtual Method Slot: 18
