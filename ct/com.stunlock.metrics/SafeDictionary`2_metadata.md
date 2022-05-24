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
		File Offset 0x01BCEE80
		Ram Offset 0x181bd0080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037CEC80
		Ram Offset 0x1837cfe80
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
		File Offset 0x037CE690
		Ram Offset 0x1837cf890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: TryGetValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037CE990
		Ram Offset 0x1837cfb90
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
		File Offset 0x037CF4A0
		Ram Offset 0x1837d06a0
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
		File Offset 0x037CDE30
		Ram Offset 0x1837cf030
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
		File Offset 0x037CD5E0
		Ram Offset 0x1837ce7e0
		Virtual Method Slot: 65535

	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037CD3B0
		Ram Offset 0x1837ce5b0
		Virtual Method Slot: 1
