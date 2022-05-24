Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal:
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

	Field: m_BytesTransferred
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_TotalFileSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x048F70F0
		Ram Offset 0x1848f7cf0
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
		File Offset 0x048F7240
		Ram Offset 0x1848f7e40
		Virtual Method Slot: 65535

	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048F71D0
		Ram Offset 0x1848f7dd0
		Virtual Method Slot: 65535

	Method: get_BytesTransferred:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: get_TotalFileSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535
