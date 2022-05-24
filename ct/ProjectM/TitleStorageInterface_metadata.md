Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface:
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

	Static Field: FilemetadataApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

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
		File Offset 0x02C36AF0
		Ram Offset 0x182c37cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.TitleStorage.CopyFileMetadataAtIndexOptions
			Default Value: 
		Parameter 1:
			Name: outMetadata
			Type: Epic.OnlineServices.TitleStorage.FileMetadata
			Default Value: 
	Method: CopyFileMetadataByFilename:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02C36BF0
		Ram Offset 0x182c37df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.TitleStorage.CopyFileMetadataByFilenameOptions
			Default Value: 
		Parameter 1:
			Name: outMetadata
			Type: Epic.OnlineServices.TitleStorage.FileMetadata
			Default Value: 
	Method: DeleteCache:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02C36CF0
		Ram Offset 0x182c37ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.TitleStorage.DeleteCacheOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.TitleStorage.OnDeleteCacheCompleteCallback
			Default Value: 
	Method: GetFileMetadataCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02C36E40
		Ram Offset 0x182c38040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.TitleStorage.GetFileMetadataCountOptions
			Default Value: 
	Method: QueryFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C374B0
		Ram Offset 0x182c386b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.TitleStorage.QueryFileOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.TitleStorage.OnQueryFileCompleteCallback
			Default Value: 
	Method: QueryFileList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C37370
		Ram Offset 0x182c38570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.TitleStorage.QueryFileListOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.TitleStorage.OnQueryFileListCompleteCallback
			Default Value: 
	Method: ReadFile:
		Accessibility: Public
		Return Type: Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest
		File Offset 0x02C375F0
		Ram Offset 0x182c387f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.TitleStorage.ReadFileOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionCallback
			Type: Epic.OnlineServices.TitleStorage.OnReadFileCompleteCallback
			Default Value: 
	Method: OnDeleteCacheCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C36EF0
		Ram Offset 0x182c380f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnFileTransferProgressCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C36F90
		Ram Offset 0x182c38190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C37070
		Ram Offset 0x182c38270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFileListCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C37110
		Ram Offset 0x182c38310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnReadFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C371B0
		Ram Offset 0x182c383b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnReadFileDataCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.TitleStorage.ReadResult
		File Offset 0x02C37250
		Ram Offset 0x182c38450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 