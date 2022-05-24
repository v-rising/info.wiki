Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PacketQueueMaxSizeBytes
		Type: System.UInt64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_PacketQueueCurrentSizeBytes
		Type: System.UInt64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_OverflowPacketLocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_OverflowPacketChannel
		Type: System.Byte
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_OverflowPacketSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x24
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x035DB960
		Ram Offset 0x1835dcb60
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_PacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: get_PacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: get_OverflowPacketLocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x035DB9D0
		Ram Offset 0x1835dcbd0
		Virtual Method Slot: 65535

	Method: get_OverflowPacketChannel:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x00C81A50
		Ram Offset 0x180c82c50
		Virtual Method Slot: 65535

	Method: get_OverflowPacketSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00DBDC70
		Ram Offset 0x180dbee70
		Virtual Method Slot: 65535
