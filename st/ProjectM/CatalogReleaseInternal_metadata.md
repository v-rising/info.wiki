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
		File Offset 0x049AE880
		Ram Offset 0x1849af480
		Virtual Method Slot: 65535

	Method: set_CompatibleAppIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AEA30
		Ram Offset 0x1849af630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: get_CompatiblePlatforms:
		Accessibility: Public
		Return Type: System.String[]
		File Offset 0x049AE920
		Ram Offset 0x1849af520
		Virtual Method Slot: 65535

	Method: set_CompatiblePlatforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AEAC0
		Ram Offset 0x1849af6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String[]
			Default Value: 
	Method: get_ReleaseNote:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x049AE9C0
		Ram Offset 0x1849af5c0
		Virtual Method Slot: 65535

	Method: set_ReleaseNote:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AEB50
		Ram Offset 0x1849af750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AE750
		Ram Offset 0x1849af350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Ecom.CatalogRelease
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AE7F0
		Ram Offset 0x1849af3f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AE6D0
		Ram Offset 0x1849af2d0
		Virtual Method Slot: 5
