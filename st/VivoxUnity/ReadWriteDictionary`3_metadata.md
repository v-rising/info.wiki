Type: VivoxUnity.Common.ReadWriteDictionary`3:
	Base Class: 
		System.Object

	Interfaces:
		VivoxUnity.IReadOnlyDictionary`2<TK,TI>
		System.Collections.Generic.IEnumerable`1<TI>
		System.Collections.IEnumerable

	Field: _items
		Type: System.Collections.Generic.Dictionary`2<TK,TI>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AfterKeyAdded
		Type: System.EventHandler`1<VivoxUnity.KeyEventArg`1<TK>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AfterValueUpdated
		Type: System.EventHandler`1<VivoxUnity.ValueEventArg`2<TK,TI>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BeforeKeyRemoved
		Type: System.EventHandler`1<VivoxUnity.KeyEventArg`1<TK>>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_Item:
		Accessibility: Public
		Return Type: TI
		File Offset 0x04E66F70
		Ram Offset 0x184e67b70
		Virtual Method Slot: 4

		Parameter 0:
			Name: key
			Type: TK
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E66FD0
		Ram Offset 0x184e67bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TK
			Default Value: 
		Parameter 1:
			Name: value
			Type: TI
			Default Value: 
	Method: Value_PropertyChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04E66D30
		Ram Offset 0x184e67930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sender
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: e
			Type: System.ComponentModel.PropertyChangedEventArgs
			Default Value: 
	Method: get_Keys:
		Accessibility: Public
		Return Type: System.Collections.Generic.ICollection`1<TK>
		File Offset 0x04E66FA0
		Ram Offset 0x184e67ba0
		Virtual Method Slot: 8

	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E66A00
		Ram Offset 0x184e67600
		Virtual Method Slot: 65535

	Method: ContainsKey:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E386E0
		Ram Offset 0x180e392e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: key
			Type: TK
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04E66AE0
		Ram Offset 0x184e676e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TK
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x049A1D40
		Ram Offset 0x1849a2940
		Virtual Method Slot: 9

	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<TI>
		File Offset 0x04E66A30
		Ram Offset 0x184e67630
		Virtual Method Slot: 6

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x04E66D00
		Ram Offset 0x184e67900
		Virtual Method Slot: 7

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E66EE0
		Ram Offset 0x184e67ae0
		Virtual Method Slot: 65535
