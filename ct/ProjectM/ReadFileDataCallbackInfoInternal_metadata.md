Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Filename
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_TotalFileSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_IsLastChunk
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: m_DataChunkLengthBytes
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_DataChunk
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x025B5AA0
		Ram Offset 0x1825b6ca0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x025B5E60
		Ram Offset 0x1825b7060
		Virtual Method Slot: 65535

	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025B5CA0
		Ram Offset 0x1825b6ea0
		Virtual Method Slot: 65535

	Method: get_TotalFileSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: get_IsLastChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x025B5DF0
		Ram Offset 0x1825b6ff0
		Virtual Method Slot: 65535

	Method: get_DataChunk:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x025B5C10
		Ram Offset 0x1825b6e10
		Virtual Method Slot: 65535
