Type: Epic.OnlineServices.P2P.SendPacketOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <RemoteUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <SocketId>k__BackingField
		Type: Epic.OnlineServices.P2P.SocketId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <Channel>k__BackingField
		Type: System.Byte
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <Data>k__BackingField
		Type: System.Byte[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <AllowDelayedDelivery>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <Reliability>k__BackingField
		Type: Epic.OnlineServices.P2P.PacketReliability
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_RemoteUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_RemoteUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_SocketId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.SocketId
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_SocketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.P2P.SocketId
			Default Value: 
	Method: get_Channel:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x00CF9AC0
		Ram Offset 0x180cfacc0
		Virtual Method Slot: 65535

	Method: set_Channel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FF7F60
		Ram Offset 0x180ff9160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: get_Data:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: get_AllowDelayedDelivery:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7FCD0
		Ram Offset 0x180d80ed0
		Virtual Method Slot: 65535

	Method: set_AllowDelayedDelivery:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E60D30
		Ram Offset 0x180e61f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Reliability:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.PacketReliability
		File Offset 0x00C94660
		Ram Offset 0x180c95860
		Virtual Method Slot: 65535

	Method: set_Reliability:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94940
		Ram Offset 0x180c95b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.P2P.PacketReliability
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
