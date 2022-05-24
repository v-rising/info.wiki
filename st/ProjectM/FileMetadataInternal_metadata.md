Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_FileSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_MD5Hash
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Filename
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_LastModifiedTime
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_UnencryptedDataSizeBytes
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_FileSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C5C4D0
		Ram Offset 0x180c5d0d0
		Virtual Method Slot: 65535

	Method: set_FileSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBF740
		Ram Offset 0x180dc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_MD5Hash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048F6630
		Ram Offset 0x1848f7230
		Virtual Method Slot: 65535

	Method: set_MD5Hash:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F68E0
		Ram Offset 0x1848f74e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048F64C0
		Ram Offset 0x1848f70c0
		Virtual Method Slot: 65535

	Method: set_Filename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F6780
		Ram Offset 0x1848f7380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LastModifiedTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x048F65A0
		Ram Offset 0x1848f71a0
		Virtual Method Slot: 65535

	Method: set_LastModifiedTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F67F0
		Ram Offset 0x1848f73f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_UnencryptedDataSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_UnencryptedDataSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F6360
		Ram Offset 0x1848f6f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F6150
		Ram Offset 0x1848f6d50
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F6070
		Ram Offset 0x1848f6c70
		Virtual Method Slot: 5
