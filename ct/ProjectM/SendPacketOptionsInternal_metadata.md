Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_RemoteUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_SocketId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Channel
		Type: System.Byte
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_DataLengthBytes
		Type: System.UInt32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_Data
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_AllowDelayedDelivery
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_Reliability
		Type: Epic.OnlineServices.P2P.PacketReliability
		Offset in Defining Type: 0x34
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5DA40
		Ram Offset 0x182e5ec40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_RemoteUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5DAB0
		Ram Offset 0x182e5ecb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_SocketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5DB20
		Ram Offset 0x182e5ed20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.P2P.SocketId
			Default Value: 
	Method: set_Channel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A70
		Ram Offset 0x180c82c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5D9B0
		Ram Offset 0x182e5ebb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: set_AllowDelayedDelivery:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5D940
		Ram Offset 0x182e5eb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_Reliability:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E6A190
		Ram Offset 0x180e6b390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.P2P.PacketReliability
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5D7E0
		Ram Offset 0x182e5e9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.SendPacketOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5D750
		Ram Offset 0x182e5e950
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5D6D0
		Ram Offset 0x182e5e8d0
		Virtual Method Slot: 5
