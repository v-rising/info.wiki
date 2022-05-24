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
		File Offset 0x04AFDA60
		Ram Offset 0x184afe660
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_LobbyId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04AFDB40
		Ram Offset 0x184afe740
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04AFDBB0
		Ram Offset 0x184afe7b0
		Virtual Method Slot: 65535

	Method: get_IsConnected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04AFDAD0
		Ram Offset 0x184afe6d0
		Virtual Method Slot: 65535

	Method: get_DisconnectReason:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535
