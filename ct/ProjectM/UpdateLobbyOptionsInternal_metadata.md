Type: Epic.OnlineServices.Lobby.UpdateLobbyOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LobbyModificationHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: set_LobbyModificationHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCF420
		Ram Offset 0x181dd0620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LobbyModification
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCF320
		Ram Offset 0x181dd0520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.UpdateLobbyOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCF390
		Ram Offset 0x181dd0590
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCF2C0
		Ram Offset 0x181dd04c0
		Virtual Method Slot: 5
