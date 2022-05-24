Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfoInternal:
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

	Field: m_TargetUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CurrentStatus
		Type: Epic.OnlineServices.Lobby.LobbyMemberStatus
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x024537D0
		Ram Offset 0x1824549d0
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
		File Offset 0x02453840
		Ram Offset 0x182454a40
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x024538B0
		Ram Offset 0x182454ab0
		Virtual Method Slot: 65535

	Method: get_CurrentStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyMemberStatus
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535
