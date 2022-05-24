Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal:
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

	Field: m_DataBufferLengthBytes
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04A73760
		Ram Offset 0x184a74360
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
		File Offset 0x04A73840
		Ram Offset 0x184a74440
		Virtual Method Slot: 65535

	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A737D0
		Ram Offset 0x184a743d0
		Virtual Method Slot: 65535

	Method: get_DataBufferLengthBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535
