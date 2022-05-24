Type: Epic.OnlineServices.P2P.PacketQueueInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_IncomingPacketQueueMaxSizeBytes
		Type: System.UInt64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_IncomingPacketQueueCurrentSizeBytes
		Type: System.UInt64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_IncomingPacketQueueCurrentPacketCount
		Type: System.UInt64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_OutgoingPacketQueueMaxSizeBytes
		Type: System.UInt64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_OutgoingPacketQueueCurrentSizeBytes
		Type: System.UInt64
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_OutgoingPacketQueueCurrentPacketCount
		Type: System.UInt64
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_IncomingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 65535

	Method: set_IncomingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_IncomingPacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: set_IncomingPacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_IncomingPacketQueueCurrentPacketCount:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_IncomingPacketQueueCurrentPacketCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010395A0
		Ram Offset 0x18103a7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_OutgoingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_OutgoingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203BF60
		Ram Offset 0x18203d160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_OutgoingPacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_OutgoingPacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82D0
		Ram Offset 0x181dd94d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_OutgoingPacketQueueCurrentPacketCount:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_OutgoingPacketQueueCurrentPacketCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DD82E0
		Ram Offset 0x181dd94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC1620
		Ram Offset 0x182ac2820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.PacketQueueInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC1660
		Ram Offset 0x182ac2860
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
