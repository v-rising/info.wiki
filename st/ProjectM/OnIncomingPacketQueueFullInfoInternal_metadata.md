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
		File Offset 0x01A1EA60
		Ram Offset 0x181a1f660
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_PacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: get_PacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: get_OverflowPacketLocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x01A1EAD0
		Ram Offset 0x181a1f6d0
		Virtual Method Slot: 65535

	Method: get_OverflowPacketChannel:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x00DB6D80
		Ram Offset 0x180db7980
		Virtual Method Slot: 65535

	Method: get_OverflowPacketSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
		Virtual Method Slot: 65535
