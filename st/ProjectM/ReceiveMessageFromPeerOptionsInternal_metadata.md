Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PeerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_DataLengthBytes
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Data
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_PeerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB530
		Ram Offset 0x1849fc130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB510
		Ram Offset 0x1849fc110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB470
		Ram Offset 0x1849fc070
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB400
		Ram Offset 0x1849fc000
		Virtual Method Slot: 5
