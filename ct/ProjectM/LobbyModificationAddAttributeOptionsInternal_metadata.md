Type: Epic.OnlineServices.Lobby.LobbyModificationAddAttributeOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Attribute
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Visibility
		Type: Epic.OnlineServices.Lobby.LobbyAttributeVisibility
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_Attribute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02454350
		Ram Offset 0x182455550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.AttributeData
			Default Value: 
	Method: set_Visibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LobbyAttributeVisibility
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02454270
		Ram Offset 0x182455470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LobbyModificationAddAttributeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024542B0
		Ram Offset 0x1824554b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02454210
		Ram Offset 0x182455410
		Virtual Method Slot: 5
