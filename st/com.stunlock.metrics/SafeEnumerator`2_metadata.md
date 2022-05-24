Type: StunMetrics.Collections.SafeEnumerator`2:
	Base Class: 
		System.ValueType

	Interfaces:
		System.Collections.Generic.IEnumerator`1<TValue>
		System.Collections.IEnumerator
		System.IDisposable

	Field: m_Inner
		Type: TEnumerator
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ReadWriteLock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DD5240
		Ram Offset 0x184dd5e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerEnumerator
			Type: TEnumerator
			Default Value: 
		Parameter 1:
			Name: readWriteLock
			Type: System.Threading.ReaderWriterLockSlim
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DD4B30
		Ram Offset 0x184dd5730
		Virtual Method Slot: 5

	Method: MoveNext:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04DD4B70
		Ram Offset 0x184dd5770
		Virtual Method Slot: 6

	Method: System.Collections.IEnumerator.Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04DD4DE0
		Ram Offset 0x184dd59e0
		Virtual Method Slot: 8

	Method: get_Current:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x04DD5480
		Ram Offset 0x184dd6080
		Virtual Method Slot: 4

	Method: System.Collections.IEnumerator.get_Current:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x04DD50A0
		Ram Offset 0x184dd5ca0
		Virtual Method Slot: 7

	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeEnumerator`2<TValue, TEnumerator>
		File Offset 0x006161E0
		Ram Offset 0x180616de0
		Virtual Method Slot: 65535
