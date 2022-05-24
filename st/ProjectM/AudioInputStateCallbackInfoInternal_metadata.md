Type: Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfoInternal:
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

	Field: m_RoomName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Status
		Type: Epic.OnlineServices.RTCAudio.RTCAudioInputStatus
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x0493FCC0
		Ram Offset 0x1849408c0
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
		File Offset 0x0493FD30
		Ram Offset 0x184940930
		Virtual Method Slot: 65535

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0493FDB0
		Ram Offset 0x1849409b0
		Virtual Method Slot: 65535

	Method: get_Status:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.RTCAudioInputStatus
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535
