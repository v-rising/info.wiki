Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ResultCode
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_RoomName
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_AudioStatus
		Type: Epic.OnlineServices.RTCAudio.RTCAudioStatus
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x04A80D50
		Ram Offset 0x184a81950
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 4

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04A80DC0
		Ram Offset 0x184a819c0
		Virtual Method Slot: 65535

	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A80E40
		Ram Offset 0x184a81a40
		Virtual Method Slot: 65535

	Method: get_AudioStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.RTCAudioStatus
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535
