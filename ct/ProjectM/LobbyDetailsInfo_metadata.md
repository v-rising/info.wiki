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
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_LobbyId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LobbyOwnerUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_LobbyOwnerUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_PermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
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
			Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
			Default Value: 
	Method: get_AvailableSlots:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00DBDC70
		Ram Offset 0x180dbee70
		Virtual Method Slot: 65535

	Method: set_AvailableSlots:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBDB10
		Ram Offset 0x180dbed10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_MaxMembers:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C76B10
		Ram Offset 0x180c77d10
		Virtual Method Slot: 65535

	Method: set_MaxMembers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E48A10
		Ram Offset 0x180e49c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_AllowInvites:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D3A130
		Ram Offset 0x180d3b330
		Virtual Method Slot: 65535

	Method: set_AllowInvites:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D3A150
		Ram Offset 0x180d3b350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_BucketId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AllowHostMigration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7FCD0
		Ram Offset 0x180d80ed0
		Virtual Method Slot: 65535

	Method: set_AllowHostMigration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E60D30
		Ram Offset 0x180e61f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_RTCRoomEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E61270
		Ram Offset 0x180e62470
		Virtual Method Slot: 65535

	Method: set_RTCRoomEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01147970
		Ram Offset 0x181148b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0244F290
		Ram Offset 0x182450490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244F670
		Ram Offset 0x182450870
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
