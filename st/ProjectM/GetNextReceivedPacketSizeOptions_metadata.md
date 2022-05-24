Type: Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <RequestedChannel>k__BackingField
		Type: System.Nullable`1<System.Byte>
		Offset in Defining Type: 0x18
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
	Method: get_RequestedChannel:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Byte>
		File Offset 0x00DBDB90
		Ram Offset 0x180dbe790
		Virtual Method Slot: 65535

	Method: set_RequestedChannel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBE3F0
		Ram Offset 0x180dbeff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Byte>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
