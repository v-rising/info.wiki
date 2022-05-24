Type: Epic.OnlineServices.Ecom.CatalogReleaseInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_CompatibleAppIdCount
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_CompatibleAppIds
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_CompatiblePlatformCount
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CompatiblePlatforms
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ReleaseNote
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_CompatibleAppIds:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x023DEEF0
		Ram Offset 0x1823e00f0
		Virtual Method Slot: 65535

	Method: set_CompatibleAppIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DF0A0
		Ram Offset 0x1823e02a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: get_CompatiblePlatforms:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x023DEF90
		Ram Offset 0x1823e0190
		Virtual Method Slot: 65535

	Method: set_CompatiblePlatforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DF130
		Ram Offset 0x1823e0330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: get_ReleaseNote:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x023DF030
		Ram Offset 0x1823e0230
		Virtual Method Slot: 65535

	Method: set_ReleaseNote:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DF1C0
		Ram Offset 0x1823e03c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DEDC0
		Ram Offset 0x1823dffc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CatalogRelease
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DEE60
		Ram Offset 0x1823e0060
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023DED40
		Ram Offset 0x1823dff40
		Virtual Method Slot: 5
