Type: Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataAtIndexOptionsInternal:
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

	Field: m_Index
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1FCA0
		Ram Offset 0x184a208a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Index:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1FA70
		Ram Offset 0x184a20670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataAtIndexOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1FB10
		Ram Offset 0x184a20710
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1F970
		Ram Offset 0x184a20570
		Virtual Method Slot: 5
