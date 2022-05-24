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
		File Offset 0x049F3940
		Ram Offset 0x1849f4540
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
		File Offset 0x049F39B0
		Ram Offset 0x1849f45b0
		Virtual Method Slot: 65535

	Method: get_TargetUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x049F3A20
		Ram Offset 0x1849f4620
		Virtual Method Slot: 65535

	Method: get_CurrentStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyMemberStatus
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535
