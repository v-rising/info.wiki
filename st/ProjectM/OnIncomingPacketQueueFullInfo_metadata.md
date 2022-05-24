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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_PacketQueueMaxSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_PacketQueueMaxSizeBytes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A1F020
		Ram Offset 0x181a1fc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_PacketQueueCurrentSizeBytes:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_PacketQueueCurrentSizeBytes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0195F720
		Ram Offset 0x181960320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: get_OverflowPacketLocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_OverflowPacketLocalUserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_OverflowPacketChannel:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x00DE3E90
		Ram Offset 0x180de4a90
		Virtual Method Slot: 65535

	Method: set_OverflowPacketChannel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082DD50
		Ram Offset 0x18082e950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Byte
			Default Value: 
	Method: get_OverflowPacketSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00109530
		Ram Offset 0x18010a130
		Virtual Method Slot: 65535

	Method: set_OverflowPacketSizeBytes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01961D60
		Ram Offset 0x181962960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01A1EB50
		Ram Offset 0x181a1f750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A1ED60
		Ram Offset 0x181a1f960
		Virtual Method Slot: 6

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
