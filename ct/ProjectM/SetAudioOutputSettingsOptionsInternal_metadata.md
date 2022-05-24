Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptionsInternal:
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

	Field: m_DeviceId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Volume
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212D320
		Ram Offset 0x18212e520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_DeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212D2B0
		Ram Offset 0x18212e4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Volume:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212D0B0
		Ram Offset 0x18212e2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212D140
		Ram Offset 0x18212e340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212D220
		Ram Offset 0x18212e420
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212D0D0
		Ram Offset 0x18212e2d0
		Virtual Method Slot: 5
