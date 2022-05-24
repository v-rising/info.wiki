Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ICallbackInfoInternal

	Field: m_ClientData
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_InviteId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x049F3400
		Ram Offset 0x1849f4000
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: get_InviteId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049F3470
		Ram Offset 0x1849f4070
		Virtual Method Slot: 65535

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x049F34E0
		Ram Offset 0x1849f40e0
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x049F3560
		Ram Offset 0x1849f4160
		Virtual Method Slot: 65535
