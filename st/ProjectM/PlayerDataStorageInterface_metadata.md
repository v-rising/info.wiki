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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopyFileMetadataAtIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A57E50
		Ram Offset 0x184a58a50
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
		File Offset 0x04A57F50
		Ram Offset 0x184a58b50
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
		File Offset 0x04A58050
		Ram Offset 0x184a58c50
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
		File Offset 0x04A581A0
		Ram Offset 0x184a58da0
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
		File Offset 0x04A582E0
		Ram Offset 0x184a58ee0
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
		File Offset 0x04A58420
		Ram Offset 0x184a59020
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
		File Offset 0x04A58E20
		Ram Offset 0x184a59a20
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
		File Offset 0x04A58CE0
		Ram Offset 0x184a598e0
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
		File Offset 0x04A58F60
		Ram Offset 0x184a59b60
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
		File Offset 0x04A59280
		Ram Offset 0x184a59e80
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
		File Offset 0x04A58500
		Ram Offset 0x184a59100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnDeleteFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A585A0
		Ram Offset 0x184a591a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnDuplicateFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A58640
		Ram Offset 0x184a59240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnFileTransferProgressCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A586E0
		Ram Offset 0x184a592e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A587C0
		Ram Offset 0x184a593c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFileListCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A58860
		Ram Offset 0x184a59460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnReadFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A58900
		Ram Offset 0x184a59500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnReadFileDataCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.PlayerDataStorage.ReadResult
		File Offset 0x04A589A0
		Ram Offset 0x184a595a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnWriteFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A58AC0
		Ram Offset 0x184a596c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnWriteFileDataCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.PlayerDataStorage.WriteResult
		File Offset 0x04A58B60
		Ram Offset 0x184a59760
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