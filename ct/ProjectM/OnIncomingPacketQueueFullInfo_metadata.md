Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ICallbackInfo
		Epic.OnlineServices.ISettable

	Field: <ClientData>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <PacketQueueMaxSizeBytes>k__BackingField
		Type: System.UInt64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <PacketQueueCurrentSizeBytes>k__BackingField
		Type: System.UInt64
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <OverflowPacketLocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <OverflowPacketChannel>k__BackingField
		Type: System.Byte
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <OverflowPacketSizeBytes>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x34
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_PacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_PacketQueueMaxSizeBytes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0203BF60
		Ram Offset 0x18203d160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_PacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_PacketQueueCurrentSizeBytes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DD82D0
		Ram Offset 0x181dd94d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_OverflowPacketLocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_OverflowPacketLocalUserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_OverflowPacketChannel:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x00D40310
		Ram Offset 0x180d41510
		Virtual Method Slot: 65535

	Method: set_OverflowPacketChannel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DCC610
		Ram Offset 0x180dcd810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: get_OverflowPacketSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00DF27C0
		Ram Offset 0x180df39c0
		Virtual Method Slot: 65535

	Method: set_OverflowPacketSizeBytes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E6A190
		Ram Offset 0x180e6b390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x035DBA50
		Ram Offset 0x1835dcc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035DBC60
		Ram Offset 0x1835dce60
		Virtual Method Slot: 6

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
