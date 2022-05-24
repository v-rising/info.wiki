Type: Epic.OnlineServices.RTC.SetSettingOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SettingName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_SettingValue
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_SettingName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D87D0
		Ram Offset 0x1848d93d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_SettingValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D8840
		Ram Offset 0x1848d9440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D8660
		Ram Offset 0x1848d9260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTC.SetSettingOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D8740
		Ram Offset 0x1848d9340
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D85F0
		Ram Offset 0x1848d91f0
		Virtual Method Slot: 5
