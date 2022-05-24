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
		File Offset 0x041CAEA0
		Ram Offset 0x1841cc0a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: key
			Type: TK
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x041CAF00
		Ram Offset 0x1841cc100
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
		File Offset 0x041CAC60
		Ram Offset 0x1841cbe60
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
		File Offset 0x041CAED0
		Ram Offset 0x1841cc0d0
		Virtual Method Slot: 8

	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x041CA930
		Ram Offset 0x1841cbb30
		Virtual Method Slot: 65535

	Method: ContainsKey:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02658AE0
		Ram Offset 0x182659ce0
		Virtual Method Slot: 5

		Parameter 0:
			Name: key
			Type: TK
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x041CAA10
		Ram Offset 0x1841cbc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TK
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C5F650
		Ram Offset 0x181c60850
		Virtual Method Slot: 9

	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<TI>
		File Offset 0x041CA960
		Ram Offset 0x1841cbb60
		Virtual Method Slot: 6

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x041CAC30
		Ram Offset 0x1841cbe30
		Virtual Method Slot: 7

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x041CAE10
		Ram Offset 0x1841cc010
		Virtual Method Slot: 65535
