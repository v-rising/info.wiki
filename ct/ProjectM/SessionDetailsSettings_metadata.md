Type: Epic.OnlineServices.Sessions.SessionDetailsSettings:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <BucketId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <NumPublicConnections>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <AllowJoinInProgress>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: <PermissionLevel>k__BackingField
		Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <InvitesAllowed>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: <SanctionsEnabled>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Method: get_BucketId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_NumPublicConnections:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_NumPublicConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_AllowJoinInProgress:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DF2540
		Ram Offset 0x180df3740
		Virtual Method Slot: 65535

	Method: set_AllowJoinInProgress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126B70
		Ram Offset 0x182127d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_PermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_PermissionLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
			Default Value: 
	Method: get_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7A380
		Ram Offset 0x180d7b580
		Virtual Method Slot: 65535

	Method: set_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010474B0
		Ram Offset 0x1810486b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7A310
		Ram Offset 0x180d7b510
		Virtual Method Slot: 65535

	Method: set_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126B80
		Ram Offset 0x182127d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02126800
		Ram Offset 0x182127a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02126A90
		Ram Offset 0x182127c90
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
