Type: Epic.OnlineServices.P2P.ReceivePacketOptionsInternal:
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

	Field: m_MaxDataSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_RequestedChannel
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B7E50
		Ram Offset 0x1825b9050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_MaxDataSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_RequestedChannel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B7EC0
		Ram Offset 0x1825b90c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Byte>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B7DB0
		Ram Offset 0x1825b8fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.P2P.ReceivePacketOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B7D20
		Ram Offset 0x1825b8f20
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B7CB0
		Ram Offset 0x1825b8eb0
		Virtual Method Slot: 5
