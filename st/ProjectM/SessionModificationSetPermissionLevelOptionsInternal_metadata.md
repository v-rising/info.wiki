Type: Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptionsInternal:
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
		Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
		Offset in Defining Type: 0x4
		Has Default: False

	Method: set_PermissionLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781200
		Ram Offset 0x184781e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CF320
		Ram Offset 0x1848cff20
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
