Type: Epic.OnlineServices.Mods.EnumerateModsOptionsInternal:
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

	Field: m_Type
		Type: Epic.OnlineServices.Mods.ModEnumerationType
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A3A780
		Ram Offset 0x184a3b380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_Type:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Mods.ModEnumerationType
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A3A6E0
		Ram Offset 0x184a3b2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Mods.EnumerateModsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A3A650
		Ram Offset 0x184a3b250
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A3A5F0
		Ram Offset 0x184a3b1f0
		Virtual Method Slot: 5
