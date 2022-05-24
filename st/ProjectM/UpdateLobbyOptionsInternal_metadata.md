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
		File Offset 0x047935D0
		Ram Offset 0x1847941d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LobbyModification
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047934D0
		Ram Offset 0x1847940d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.UpdateLobbyOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04793540
		Ram Offset 0x184794140
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04793470
		Ram Offset 0x184794070
		Virtual Method Slot: 5
