Type: Epic.OnlineServices.Lobby.AttributeInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Data
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Visibility
		Type: Epic.OnlineServices.Lobby.LobbyAttributeVisibility
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Data:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.AttributeData
		File Offset 0x0493DC10
		Ram Offset 0x18493e810
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493DC90
		Ram Offset 0x18493e890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.AttributeData
			Default Value: 
	Method: get_Visibility:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyAttributeVisibility
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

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
		File Offset 0x0493DBD0
		Ram Offset 0x18493e7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.Attribute
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493DB30
		Ram Offset 0x18493e730
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493DAD0
		Ram Offset 0x18493e6d0
		Virtual Method Slot: 5
