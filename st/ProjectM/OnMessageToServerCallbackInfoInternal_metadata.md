Type: Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_MessageData
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_MessageDataSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x01A20470
		Ram Offset 0x181a21070
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_MessageData:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01A204E0
		Ram Offset 0x181a210e0
		Virtual Method Slot: 65535
