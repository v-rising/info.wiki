Type: Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_MaxLobbyMembers
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_PermissionLevel
		Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_PresenceEnabled
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_AllowInvites
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: m_BucketId
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_DisableHostMigration
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_EnableRTCRoom
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: m_LocalRTCOptions
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_LobbyId
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4CF0
		Ram Offset 0x182ad5ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_MaxLobbyMembers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_PermissionLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC630
		Ram Offset 0x180dcd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LobbyPermissionLevel
			Default Value: 
	Method: set_PresenceEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4D60
		Ram Offset 0x182ad5f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_AllowInvites:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4A40
		Ram Offset 0x182ad5c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_BucketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4AB0
		Ram Offset 0x182ad5cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_DisableHostMigration:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4B20
		Ram Offset 0x182ad5d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_EnableRTCRoom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4B90
		Ram Offset 0x182ad5d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_LocalRTCOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4C70
		Ram Offset 0x182ad5e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Lobby.LocalRTCOptions
			Default Value: 
	Method: set_LobbyId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4C00
		Ram Offset 0x182ad5e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD4730
		Ram Offset 0x182ad5930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Lobby.CreateLobbyOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD49B0
		Ram Offset 0x182ad5bb0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD46B0
		Ram Offset 0x182ad58b0
		Virtual Method Slot: 5
