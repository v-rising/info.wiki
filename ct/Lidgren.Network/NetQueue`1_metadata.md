Type: Lidgren.Network.NetQueue`1:
	Base Class: 
		System.Object

	Interfaces:

	Field: m_items
		Type: T[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_lock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_size
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_head
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03624990
		Ram Offset 0x183625b90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03624750
		Ram Offset 0x183625950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initialCapacity
			Type: System.Int32
			Default Value: 
	Method: Enqueue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03623820
		Ram Offset 0x183624a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: SetCapacity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03623A30
		Ram Offset 0x183624c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newCapacity
			Type: System.Int32
			Default Value: 
	Method: TryDequeue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03623B80
		Ram Offset 0x183624d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: TryDrain:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03624540
		Ram Offset 0x183625740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: addTo
			Type: System.Collections.Generic.IList`1<T>
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03623630
		Ram Offset 0x183624830
		Virtual Method Slot: 65535
