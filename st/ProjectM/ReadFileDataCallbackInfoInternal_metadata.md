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
		File Offset 0x049F9550
		Ram Offset 0x1849fa150
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x049F9910
		Ram Offset 0x1849fa510
		Virtual Method Slot: 65535

	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049F9750
		Ram Offset 0x1849fa350
		Virtual Method Slot: 65535

	Method: get_TotalFileSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: get_IsLastChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049F98A0
		Ram Offset 0x1849fa4a0
		Virtual Method Slot: 65535

	Method: get_DataChunk:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x049F96C0
		Ram Offset 0x1849fa2c0
		Virtual Method Slot: 65535
