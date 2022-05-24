Type: Epic.OnlineServices.Mods.ModInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ModsCount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_Mods
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Type
		Type: Epic.OnlineServices.Mods.ModEnumerationType
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Mods:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Mods.ModIdentifier[]
		File Offset 0x035C6810
		Ram Offset 0x1835c7a10
		Virtual Method Slot: 65535

	Method: set_Mods:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C68A0
		Ram Offset 0x1835c7aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Mods.ModIdentifier[]
			Default Value: 
	Method: get_Type:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Mods.ModEnumerationType
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Mods.ModEnumerationType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C6730
		Ram Offset 0x1835c7930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Mods.ModInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C6770
		Ram Offset 0x1835c7970
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C66D0
		Ram Offset 0x1835c78d0
		Virtual Method Slot: 5
