Type: StunMetrics.Collections.SafeDictionary`2:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunMetrics.Collections.SafeDictionary`2/SafeEnumerator

	Field: _Lock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Dictionary
		Type: System.Collections.Generic.Dictionary`2<TKey,TValue>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FED020
		Ram Offset 0x181fedc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DD3FC0
		Ram Offset 0x184dd4bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: equalityCompararer
			Type: System.Collections.Generic.IEqualityComparer`1<TKey>
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04DD39D0
		Ram Offset 0x184dd45d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: TryGetValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04DD3CD0
		Ram Offset 0x184dd48d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DD47E0
		Ram Offset 0x184dd53e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x04DD3170
		Ram Offset 0x184dd3d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeDictionary`2/SafeEnumerator<TKey, TValue>
		File Offset 0x04DD2920
		Ram Offset 0x184dd3520
		Virtual Method Slot: 65535

	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04DD26F0
		Ram Offset 0x184dd32f0
		Virtual Method Slot: 1
