Type: Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LobbyId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LobbyOwnerUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_PermissionLevel
		Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_AvailableSlots
		Type: System.UInt32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: m_MaxMembers
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_AllowInvites
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: m_BucketId
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_AllowHostMigration
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_RTCRoomEnabled
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Method: get_LobbyId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0244EE90
		Ram Offset 0x182450090
		Virtual Method Slot: 65535

	Method: set_LobbyId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244F140
		Ram Offset 0x182450340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LobbyOwnerUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0244EF00
		Ram Offset 0x182450100
		Virtual Method Slot: 65535

	Method: set_LobbyOwnerUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244F1B0
		Ram Offset 0x1824503b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_PermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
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
			Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
			Default Value: 
	Method: get_AvailableSlots:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D37F80
		Ram Offset 0x180d39180
		Virtual Method Slot: 65535

	Method: set_AvailableSlots:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FF6BE0
		Ram Offset 0x180ff7de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_MaxMembers:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_MaxMembers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_AllowInvites:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0244EDB0
		Ram Offset 0x18244ffb0
		Virtual Method Slot: 65535

	Method: set_AllowInvites:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244F060
		Ram Offset 0x182450260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_BucketId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0244EE20
		Ram Offset 0x182450020
		Virtual Method Slot: 65535

	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244F0D0
		Ram Offset 0x1824502d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AllowHostMigration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0244ED40
		Ram Offset 0x18244ff40
		Virtual Method Slot: 65535

	Method: set_AllowHostMigration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244EFF0
		Ram Offset 0x1824501f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_RTCRoomEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0244EF80
		Ram Offset 0x182450180
		Virtual Method Slot: 65535

	Method: set_RTCRoomEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244F220
		Ram Offset 0x182450420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244EB10
		Ram Offset 0x18244fd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244EA80
		Ram Offset 0x18244fc80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244EA00
		Ram Offset 0x18244fc00
		Virtual Method Slot: 5
