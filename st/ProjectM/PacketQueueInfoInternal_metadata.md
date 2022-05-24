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
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 65535

	Method: set_IncomingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_IncomingPacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: set_IncomingPacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_IncomingPacketQueueCurrentPacketCount:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_IncomingPacketQueueCurrentPacketCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004AC520
		Ram Offset 0x1804ad120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_OutgoingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_OutgoingPacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A1F020
		Ram Offset 0x181a1fc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_OutgoingPacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_OutgoingPacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0195F720
		Ram Offset 0x181960320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_OutgoingPacketQueueCurrentPacketCount:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_OutgoingPacketQueueCurrentPacketCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479BBB0
		Ram Offset 0x18479c7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B61DE0
		Ram Offset 0x184b629e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.PacketQueueInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B61E20
		Ram Offset 0x184b62a20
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
