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
		File Offset 0x01A1FC30
		Ram Offset 0x181a20830
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: get_MessageData:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01A1FCA0
		Ram Offset 0x181a208a0
		Virtual Method Slot: 65535
