Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfoInternal:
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

	Field: m_UnregisteredPlayers
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_UnregisteredPlayersCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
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
		File Offset 0x0478EEA0
		Ram Offset 0x18478faa0
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 4

	Method: get_UnregisteredPlayers:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId[]
		File Offset 0x0478EF10
		Ram Offset 0x18478fb10
		Virtual Method Slot: 65535
