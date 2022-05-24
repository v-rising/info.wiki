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
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: set_OutgoingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010395A0
		Ram Offset 0x18103a7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021302E0
		Ram Offset 0x1821314e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.SetPacketQueueSizeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02130250
		Ram Offset 0x182131450
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5
