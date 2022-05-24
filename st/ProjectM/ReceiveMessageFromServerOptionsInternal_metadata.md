Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_DataLengthBytes
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_Data
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB6D0
		Ram Offset 0x1849fc2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB620
		Ram Offset 0x1849fc220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB640
		Ram Offset 0x1849fc240
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FB5C0
		Ram Offset 0x1849fc1c0
		Virtual Method Slot: 5
