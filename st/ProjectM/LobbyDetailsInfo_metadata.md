Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <LobbyId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <LobbyOwnerUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <PermissionLevel>k__BackingField
		Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <AvailableSlots>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: <MaxMembers>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <AllowInvites>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: <BucketId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <AllowHostMigration>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <RTCRoomEnabled>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x39
		Has Default: False

	Method: get_LobbyId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_LobbyId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LobbyOwnerUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_LobbyOwnerUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_PermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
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
			Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
			Default Value: 
	Method: get_AvailableSlots:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
		Virtual Method Slot: 65535

	Method: set_AvailableSlots:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012E6020
		Ram Offset 0x1812e6c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_MaxMembers:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00BD09C0
		Ram Offset 0x180bd15c0
		Virtual Method Slot: 65535

	Method: set_MaxMembers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD09E0
		Ram Offset 0x180bd15e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_AllowInvites:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01123CF0
		Ram Offset 0x1811248f0
		Virtual Method Slot: 65535

	Method: set_AllowInvites:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01123D00
		Ram Offset 0x181124900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_BucketId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AllowHostMigration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF30
		Ram Offset 0x1808bdb30
		Virtual Method Slot: 65535

	Method: set_AllowHostMigration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008BCF60
		Ram Offset 0x1808bdb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_RTCRoomEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF40
		Ram Offset 0x1808bdb40
		Virtual Method Slot: 65535

	Method: set_RTCRoomEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008BCF70
		Ram Offset 0x1808bdb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049EF400
		Ram Offset 0x1849f0000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EF7E0
		Ram Offset 0x1849f03e0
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
