Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <FileSizeBytes>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <MD5Hash>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <Filename>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <LastModifiedTime>k__BackingField
		Type: System.Nullable`1<System.DateTimeOffset>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <UnencryptedDataSizeBytes>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_FileSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_FileSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_MD5Hash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_MD5Hash:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_Filename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_LastModifiedTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x04540460
		Ram Offset 0x184541060
		Virtual Method Slot: 65535

	Method: set_LastModifiedTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F7060
		Ram Offset 0x1848f7c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_UnencryptedDataSizeBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01A00D40
		Ram Offset 0x181a01940
		Virtual Method Slot: 65535

	Method: set_UnencryptedDataSizeBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A01080
		Ram Offset 0x181a01c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x048F6A30
		Ram Offset 0x1848f7630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F6950
		Ram Offset 0x1848f7550
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
