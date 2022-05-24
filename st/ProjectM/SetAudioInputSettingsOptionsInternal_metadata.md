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
		File Offset 0x048D3BC0
		Ram Offset 0x1848d47c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_DeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D3B50
		Ram Offset 0x1848d4750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Volume:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0250BCD0
		Ram Offset 0x18250c8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: set_PlatformAEC:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D3C30
		Ram Offset 0x1848d4830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D3A20
		Ram Offset 0x1848d4620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D3990
		Ram Offset 0x1848d4590
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D3920
		Ram Offset 0x1848d4520
		Virtual Method Slot: 5
