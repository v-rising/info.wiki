Type: Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_BucketId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_NumPublicConnections
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_AllowJoinInProgress
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_PermissionLevel
		Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_InvitesAllowed
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: m_SanctionsEnabled
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_BucketId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x021264F0
		Ram Offset 0x1821276f0
		Virtual Method Slot: 65535

	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021266B0
		Ram Offset 0x1821278b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_NumPublicConnections:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_NumPublicConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_AllowJoinInProgress:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02126480
		Ram Offset 0x182127680
		Virtual Method Slot: 65535

	Method: set_AllowJoinInProgress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126640
		Ram Offset 0x182127840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_PermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_PermissionLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
			Default Value: 
	Method: get_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02126560
		Ram Offset 0x182127760
		Virtual Method Slot: 65535

	Method: set_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126720
		Ram Offset 0x182127920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x021265D0
		Ram Offset 0x1821277d0
		Virtual Method Slot: 65535

	Method: set_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126790
		Ram Offset 0x182127990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126260
		Ram Offset 0x182127460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021263F0
		Ram Offset 0x1821275f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126200
		Ram Offset 0x182127400
		Virtual Method Slot: 5
