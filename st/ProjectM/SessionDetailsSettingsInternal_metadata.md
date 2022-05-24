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
		File Offset 0x048CD290
		Ram Offset 0x1848cde90
		Virtual Method Slot: 65535

	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CD450
		Ram Offset 0x1848ce050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_NumPublicConnections:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_NumPublicConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_AllowJoinInProgress:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048CD220
		Ram Offset 0x1848cde20
		Virtual Method Slot: 65535

	Method: set_AllowJoinInProgress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CD3E0
		Ram Offset 0x1848cdfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_PermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_PermissionLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
			Default Value: 
	Method: get_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048CD300
		Ram Offset 0x1848cdf00
		Virtual Method Slot: 65535

	Method: set_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CD4C0
		Ram Offset 0x1848ce0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048CD370
		Ram Offset 0x1848cdf70
		Virtual Method Slot: 65535

	Method: set_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CD530
		Ram Offset 0x1848ce130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CD000
		Ram Offset 0x1848cdc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sessions.SessionDetailsSettings
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CD190
		Ram Offset 0x1848cdd90
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CCFA0
		Ram Offset 0x1848cdba0
		Virtual Method Slot: 5
