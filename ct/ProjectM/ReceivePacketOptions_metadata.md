Type: Epic.OnlineServices.P2P.ReceivePacketOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <MaxDataSizeBytes>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <RequestedChannel>k__BackingField
		Type: System.Nullable`1<System.Byte>
		Offset in Defining Type: 0x1C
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
	Method: get_MaxDataSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_MaxDataSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_RequestedChannel:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Byte>
		File Offset 0x025B7F40
		Ram Offset 0x1825b9140
		Virtual Method Slot: 65535

	Method: set_RequestedChannel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B7F50
		Ram Offset 0x1825b9150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Byte>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
