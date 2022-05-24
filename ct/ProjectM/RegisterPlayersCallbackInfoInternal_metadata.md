Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfoInternal:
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

	Field: m_RegisteredPlayers
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_RegisteredPlayersCount
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_SanctionedPlayers
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_SanctionedPlayersCount
		Type: System.UInt32
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00D2CE80
		Ram Offset 0x180d2e080
		Virtual Method Slot: 65535

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x025BC740
		Ram Offset 0x1825bd940
		Virtual Method Slot: 65535

	Method: get_ClientDataAddress:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x00D2CE90
		Ram Offset 0x180d2e090
		Virtual Method Slot: 4

	Method: get_RegisteredPlayers:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId[]
		File Offset 0x025BC7B0
		Ram Offset 0x1825bd9b0
		Virtual Method Slot: 65535

	Method: get_SanctionedPlayers:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId[]
		File Offset 0x025BC840
		Ram Offset 0x1825bda40
		Virtual Method Slot: 65535
