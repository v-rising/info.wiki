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
		File Offset 0x049EF000
		Ram Offset 0x1849efc00
		Virtual Method Slot: 65535

	Method: set_LobbyId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EF2B0
		Ram Offset 0x1849efeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LobbyOwnerUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x049EF070
		Ram Offset 0x1849efc70
		Virtual Method Slot: 65535

	Method: set_LobbyOwnerUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EF320
		Ram Offset 0x1849eff20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_PermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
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
			Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
			Default Value: 
	Method: get_AvailableSlots:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535

	Method: set_AvailableSlots:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011386E0
		Ram Offset 0x1811392e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_MaxMembers:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_MaxMembers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_AllowInvites:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049EEF20
		Ram Offset 0x1849efb20
		Virtual Method Slot: 65535

	Method: set_AllowInvites:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EF1D0
		Ram Offset 0x1849efdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_BucketId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049EEF90
		Ram Offset 0x1849efb90
		Virtual Method Slot: 65535

	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EF240
		Ram Offset 0x1849efe40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_AllowHostMigration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049EEEB0
		Ram Offset 0x1849efab0
		Virtual Method Slot: 65535

	Method: set_AllowHostMigration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EF160
		Ram Offset 0x1849efd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_RTCRoomEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049EF0F0
		Ram Offset 0x1849efcf0
		Virtual Method Slot: 65535

	Method: set_RTCRoomEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EF390
		Ram Offset 0x1849eff90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EEC80
		Ram Offset 0x1849ef880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EEBF0
		Ram Offset 0x1849ef7f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EEB70
		Ram Offset 0x1849ef770
		Virtual Method Slot: 5
