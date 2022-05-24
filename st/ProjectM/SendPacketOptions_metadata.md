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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_RemoteUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_RemoteUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_SocketId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.SocketId
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_SocketId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.P2P.SocketId
			Default Value: 
	Method: get_Channel:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x00D7E240
		Ram Offset 0x180d7ee40
		Virtual Method Slot: 65535

	Method: set_Channel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E270
		Ram Offset 0x180d7ee70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: get_Data:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte[]
			Default Value: 
	Method: get_AllowDelayedDelivery:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x008BCF30
		Ram Offset 0x1808bdb30
		Virtual Method Slot: 65535

	Method: set_AllowDelayedDelivery:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008BCF60
		Ram Offset 0x1808bdb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Reliability:
		Accessibility: Public
		Return Type: Epic.OnlineServices.P2P.PacketReliability
		File Offset 0x018A9330
		Ram Offset 0x1818a9f30
		Virtual Method Slot: 65535

	Method: set_Reliability:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A9340
		Ram Offset 0x1818a9f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.P2P.PacketReliability
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
