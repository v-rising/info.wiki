Type: Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LobbyDetailsHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_PresenceEnabled
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_LocalRTCOptions
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_LobbyDetailsHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D93C0
		Ram Offset 0x1849d9fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LobbyDetails
			Default Value: 
	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D94B0
		Ram Offset 0x1849da0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_PresenceEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9520
		Ram Offset 0x1849da120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_LocalRTCOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9430
		Ram Offset 0x1849da030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LocalRTCOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9280
		Ram Offset 0x1849d9e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.JoinLobbyOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D91F0
		Ram Offset 0x1849d9df0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D9170
		Ram Offset 0x1849d9d70
		Virtual Method Slot: 5
