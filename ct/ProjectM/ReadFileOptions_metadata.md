Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <Filename>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <ReadChunkLengthBytes>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <ReadFileDataCallback>k__BackingField
		Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <FileTransferProgressCallback>k__BackingField
		Type: Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallback
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_Filename:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_Filename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ReadChunkLengthBytes:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_ReadChunkLengthBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_ReadFileDataCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_ReadFileDataCallback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback
			Default Value: 
	Method: get_FileTransferProgressCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallback
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_FileTransferProgressCallback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallback
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
