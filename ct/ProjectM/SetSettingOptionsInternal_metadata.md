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
		File Offset 0x02131C00
		Ram Offset 0x182132e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_SettingValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131C70
		Ram Offset 0x182132e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131A90
		Ram Offset 0x182132c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTC.SetSettingOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131B70
		Ram Offset 0x182132d70
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131A20
		Ram Offset 0x182132c20
		Virtual Method Slot: 5
