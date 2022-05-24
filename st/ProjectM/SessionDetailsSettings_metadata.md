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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_NumPublicConnections:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_NumPublicConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_AllowJoinInProgress:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02382D20
		Ram Offset 0x182383920
		Virtual Method Slot: 65535

	Method: set_AllowJoinInProgress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADE470
		Ram Offset 0x182adf070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_PermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_PermissionLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Sessions.OnlineSessionPermissionLevel
			Default Value: 
	Method: get_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x021D55B0
		Ram Offset 0x1821d61b0
		Virtual Method Slot: 65535

	Method: set_InvitesAllowed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0280CD00
		Ram Offset 0x18280d900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x021D5540
		Ram Offset 0x1821d6140
		Virtual Method Slot: 65535

	Method: set_SanctionsEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02509BE0
		Ram Offset 0x18250a7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048CD5A0
		Ram Offset 0x1848ce1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Sessions.SessionDetailsSettingsInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CD830
		Ram Offset 0x1848ce430
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
