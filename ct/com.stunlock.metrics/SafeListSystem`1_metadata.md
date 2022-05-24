Type: StunMetrics.Collections.SafeListSystem`1:
	Base Class: 
		System.Object

	Interfaces:

	Field: _ListSystem
		Type: StunMetrics.Collections.ListSystem`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ReadWriteLock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037D14A0
		Ram Offset 0x1837d26a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListNodeId
		File Offset 0x037D0F10
		Ram Offset 0x1837d2110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: toList
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 
	Method: RemoveList:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037D1280
		Ram Offset 0x1837d2480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeEnumerator`2<T, StunMetrics.Collections.ListSystem`1/Enumerator<T>>
		File Offset 0x037D1190
		Ram Offset 0x1837d2390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 