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
		File Offset 0x04D251D0
		Ram Offset 0x184d25dd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D24F90
		Ram Offset 0x184d25b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initialCapacity
			Type: System.Int32
			Default Value: 
	Method: Enqueue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D24060
		Ram Offset 0x184d24c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: SetCapacity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04D24270
		Ram Offset 0x184d24e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newCapacity
			Type: System.Int32
			Default Value: 
	Method: TryDequeue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D243C0
		Ram Offset 0x184d24fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: TryDrain:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04D24D80
		Ram Offset 0x184d25980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: addTo
			Type: System.Collections.Generic.IList`1<T>
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D23E70
		Ram Offset 0x184d24a70
		Virtual Method Slot: 65535
