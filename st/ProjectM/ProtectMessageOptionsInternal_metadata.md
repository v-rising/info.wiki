Type: Epic.OnlineServices.AntiCheatClient.ProtectMessageOptionsInternal:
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

	Field: m_OutBufferSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04830BC0
		Ram Offset 0x1848317c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: set_OutBufferSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048309F0
		Ram Offset 0x1848315f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatClient.ProtectMessageOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04830A30
		Ram Offset 0x184831630
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04830920
		Ram Offset 0x184831520
		Virtual Method Slot: 5
