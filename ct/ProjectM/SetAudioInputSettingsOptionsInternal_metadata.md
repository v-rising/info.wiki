Type: Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptionsInternal:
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

	Field: m_PlatformAEC
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212CFD0
		Ram Offset 0x18212e1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_DeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212CF60
		Ram Offset 0x18212e160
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
	Method: set_PlatformAEC:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212D040
		Ram Offset 0x18212e240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212CE30
		Ram Offset 0x18212e030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212CDA0
		Ram Offset 0x18212dfa0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0212CD30
		Ram Offset 0x18212df30
		Virtual Method Slot: 5
