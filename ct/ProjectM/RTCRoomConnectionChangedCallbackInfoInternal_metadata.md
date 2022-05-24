Type: Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LobbyId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_IsConnected
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_DisconnectReason
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x028F63F0
		Ram Offset 0x1828f75f0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: get_LobbyId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x028F64D0
		Ram Offset 0x1828f76d0
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x028F6540
		Ram Offset 0x1828f7740
		Virtual Method Slot: 65535

	Method: get_IsConnected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x028F6460
		Ram Offset 0x1828f7660
		Virtual Method Slot: 65535

	Method: get_DisconnectReason:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00D37F80
		Ram Offset 0x180d39180
		Virtual Method Slot: 65535
