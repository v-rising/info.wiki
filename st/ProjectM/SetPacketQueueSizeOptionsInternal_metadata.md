Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_IncomingPacketQueueMaxSizeBytes
		Type: System.UInt64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_OutgoingPacketQueueMaxSizeBytes
		Type: System.UInt64
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_IncomingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: set_OutgoingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004AC520
		Ram Offset 0x1804ad120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D6EB0
		Ram Offset 0x1848d7ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D6E20
		Ram Offset 0x1848d7a20
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5
