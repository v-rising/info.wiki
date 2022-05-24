Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_MessageData
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_MessageDataSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x035DCB20
		Ram Offset 0x1835ddd20
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 65535

	Method: get_MessageData:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x035DCB90
		Ram Offset 0x1835ddd90
		Virtual Method Slot: 65535
