Type: Epic.OnlineServices.Lobby.LobbyModificationSetInvitesAllowedOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_InvitesAllowed
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: set_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C18B20
		Ram Offset 0x184c19720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C18AA0
		Ram Offset 0x184c196a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetInvitesAllowedOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C18A10
		Ram Offset 0x184c19610
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5
