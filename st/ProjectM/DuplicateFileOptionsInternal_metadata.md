Type: Epic.OnlineServices.PlayerDataStorage.DuplicateFileOptionsInternal:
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

	Field: m_SourceFilename
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_DestinationFilename
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A2C730
		Ram Offset 0x184a2d330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_SourceFilename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A2C7A0
		Ram Offset 0x184a2d3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_DestinationFilename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A2C6C0
		Ram Offset 0x184a2d2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A2C590
		Ram Offset 0x184a2d190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PlayerDataStorage.DuplicateFileOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A2C500
		Ram Offset 0x184a2d100
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A2C480
		Ram Offset 0x184a2d080
		Virtual Method Slot: 5
