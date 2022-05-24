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
		File Offset 0x022D7120
		Ram Offset 0x1822d8320
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D71A0
		Ram Offset 0x1822d83a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.AttributeData
			Default Value: 
	Method: get_Visibility:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyAttributeVisibility
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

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
		File Offset 0x022D70E0
		Ram Offset 0x1822d82e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.Attribute
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D7040
		Ram Offset 0x1822d8240
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D6FE0
		Ram Offset 0x1822d81e0
		Virtual Method Slot: 5
