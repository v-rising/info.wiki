Type: Epic.OnlineServices.Platform.WindowsRTCOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PlatformSpecificOptions
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_PlatformSpecificOptions:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions
		File Offset 0x02727400
		Ram Offset 0x182728600
		Virtual Method Slot: 65535

	Method: set_PlatformSpecificOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02727480
		Ram Offset 0x182728680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.WindowsRTCOptionsPlatformSpecificOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027273E0
		Ram Offset 0x1827285e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.WindowsRTCOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02727350
		Ram Offset 0x182728550
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027272F0
		Ram Offset 0x1827284f0
		Virtual Method Slot: 5
