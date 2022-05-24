Type: Epic.OnlineServices.Lobby.LobbyModificationSetPermissionLevelOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PermissionLevel
		Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
		Offset in Defining Type: 0x4
		Has Default: False

	Method: set_PermissionLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBCFF0
		Ram Offset 0x181dbe1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetPermissionLevelOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EED860
		Ram Offset 0x182eeea60
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5
