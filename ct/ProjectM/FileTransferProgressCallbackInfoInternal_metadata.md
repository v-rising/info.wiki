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
		File Offset 0x02260200
		Ram Offset 0x182261400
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
		File Offset 0x02260350
		Ram Offset 0x182261550
		Virtual Method Slot: 65535

	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022602E0
		Ram Offset 0x1822614e0
		Virtual Method Slot: 65535

	Method: get_BytesTransferred:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: get_TotalFileSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D37F80
		Ram Offset 0x180d39180
		Virtual Method Slot: 65535
