Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptionsInternal:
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
		File Offset 0x049F4680
		Ram Offset 0x1849f5280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.AttributeData
			Default Value: 
	Method: set_Visibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LobbyAttributeVisibility
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049F45A0
		Ram Offset 0x1849f51a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049F45E0
		Ram Offset 0x1849f51e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049F4540
		Ram Offset 0x1849f5140
		Virtual Method Slot: 5
