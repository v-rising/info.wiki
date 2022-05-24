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
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 65535

	Method: set_FileSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_MD5Hash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0225F740
		Ram Offset 0x182260940
		Virtual Method Slot: 65535

	Method: set_MD5Hash:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225F9F0
		Ram Offset 0x182260bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0225F5D0
		Ram Offset 0x1822607d0
		Virtual Method Slot: 65535

	Method: set_Filename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225F890
		Ram Offset 0x182260a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LastModifiedTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x0225F6B0
		Ram Offset 0x1822608b0
		Virtual Method Slot: 65535

	Method: set_LastModifiedTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225F900
		Ram Offset 0x182260b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_UnencryptedDataSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_UnencryptedDataSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225F470
		Ram Offset 0x182260670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225F260
		Ram Offset 0x182260460
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225F180
		Ram Offset 0x182260380
		Virtual Method Slot: 5
