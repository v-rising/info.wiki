Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: CopyfilemetadataatindexoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyfilemetadatabyfilenameoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DeletecacheoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DeletefileoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: DuplicatefileoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FileMaxSizeBytes
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 67108864

	Static Field: FilemetadataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FilenameMaxLengthBytes
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: GetfilemetadatacountoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryfilelistoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryfileoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ReadfileoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: WritefileoptionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopyFileMetadataAtIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025B0A70
		Ram Offset 0x1825b1c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: copyFileMetadataOptions
			Type: Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataAtIndexOptions
			Default Value: 
		Parameter 1:
			Name: outMetadata
			Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
			Default Value: 
	Method: CopyFileMetadataByFilename:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025B0B70
		Ram Offset 0x1825b1d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: copyFileMetadataOptions
			Type: Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataByFilenameOptions
			Default Value: 
		Parameter 1:
			Name: outMetadata
			Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
			Default Value: 
	Method: DeleteCache:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025B0C70
		Ram Offset 0x1825b1e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.PlayerDataStorage.DeleteCacheOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnDeleteCacheCompleteCallback
			Default Value: 
	Method: DeleteFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0DC0
		Ram Offset 0x1825b1fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deleteOptions
			Type: Epic.OnlineServices.PlayerDataStorage.DeleteFileOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnDeleteFileCompleteCallback
			Default Value: 
	Method: DuplicateFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0F00
		Ram Offset 0x1825b2100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: duplicateOptions
			Type: Epic.OnlineServices.PlayerDataStorage.DuplicateFileOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnDuplicateFileCompleteCallback
			Default Value: 
	Method: GetFileMetadataCount:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025B1040
		Ram Offset 0x1825b2240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getFileMetadataCountOptions
			Type: Epic.OnlineServices.PlayerDataStorage.GetFileMetadataCountOptions
			Default Value: 
		Parameter 1:
			Name: outFileMetadataCount
			Type: System.Int32
			Default Value: 
	Method: QueryFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B1A40
		Ram Offset 0x1825b2c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queryFileOptions
			Type: Epic.OnlineServices.PlayerDataStorage.QueryFileOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnQueryFileCompleteCallback
			Default Value: 
	Method: QueryFileList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B1900
		Ram Offset 0x1825b2b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queryFileListOptions
			Type: Epic.OnlineServices.PlayerDataStorage.QueryFileListOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnQueryFileListCompleteCallback
			Default Value: 
	Method: ReadFile:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageFileTransferRequest
		File Offset 0x025B1B80
		Ram Offset 0x1825b2d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: readOptions
			Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileCompleteCallback
			Default Value: 
	Method: WriteFile:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageFileTransferRequest
		File Offset 0x025B1EA0
		Ram Offset 0x1825b30a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writeOptions
			Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileCompleteCallback
			Default Value: 
	Method: OnDeleteCacheCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025B1120
		Ram Offset 0x1825b2320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnDeleteFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025B11C0
		Ram Offset 0x1825b23c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnDuplicateFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025B1260
		Ram Offset 0x1825b2460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnFileTransferProgressCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025B1300
		Ram Offset 0x1825b2500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025B13E0
		Ram Offset 0x1825b25e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFileListCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025B1480
		Ram Offset 0x1825b2680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnReadFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025B1520
		Ram Offset 0x1825b2720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnReadFileDataCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.PlayerDataStorage.ReadResult
		File Offset 0x025B15C0
		Ram Offset 0x1825b27c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnWriteFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x025B16E0
		Ram Offset 0x1825b28e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnWriteFileDataCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.PlayerDataStorage.WriteResult
		File Offset 0x025B1780
		Ram Offset 0x1825b2980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outDataBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outDataWritten
			Type: System.UInt32
			Default Value: 