Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientHandle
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

	Method: set_ClientHandle:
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
		File Offset 0x049FB370
		Ram Offset 0x1849fbf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB2B0
		Ram Offset 0x1849fbeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB2D0
		Ram Offset 0x1849fbed0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB240
		Ram Offset 0x1849fbe40
		Virtual Method Slot: 5
