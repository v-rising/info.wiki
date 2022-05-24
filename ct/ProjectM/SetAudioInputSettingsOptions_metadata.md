Type: Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <DeviceId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <Volume>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <PlatformAEC>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x24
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
	Method: get_DeviceId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_DeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Volume:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01BCBAB0
		Ram Offset 0x181bcccb0
		Virtual Method Slot: 65535

	Method: set_Volume:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212D0C0
		Ram Offset 0x18212e2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_PlatformAEC:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7A380
		Ram Offset 0x180d7b580
		Virtual Method Slot: 65535

	Method: set_PlatformAEC:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010474B0
		Ram Offset 0x1810486b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
