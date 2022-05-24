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
	Method: get_DeviceId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_DeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Volume:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A061E0
		Ram Offset 0x181a06de0
		Virtual Method Slot: 65535

	Method: set_Volume:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A06280
		Ram Offset 0x181a06e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_PlatformAEC:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x021D55B0
		Ram Offset 0x1821d61b0
		Virtual Method Slot: 65535

	Method: set_PlatformAEC:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0280CD00
		Ram Offset 0x18280d900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
