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
		File Offset 0x04BC9A90
		Ram Offset 0x184bca690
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
		File Offset 0x04BC9B90
		Ram Offset 0x184bca790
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
		File Offset 0x04BC9C90
		Ram Offset 0x184bca890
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
		File Offset 0x04BC9DE0
		Ram Offset 0x184bca9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.TitleStorage.GetFileMetadataCountOptions
			Default Value: 
	Method: QueryFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BCA450
		Ram Offset 0x184bcb050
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
		File Offset 0x04BCA310
		Ram Offset 0x184bcaf10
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
		File Offset 0x04BCA590
		Ram Offset 0x184bcb190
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
		File Offset 0x04BC9E90
		Ram Offset 0x184bcaa90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnFileTransferProgressCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04BC9F30
		Ram Offset 0x184bcab30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04BCA010
		Ram Offset 0x184bcac10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryFileListCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04BCA0B0
		Ram Offset 0x184bcacb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnReadFileCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04BCA150
		Ram Offset 0x184bcad50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnReadFileDataCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: Epic.OnlineServices.TitleStorage.ReadResult
		File Offset 0x04BCA1F0
		Ram Offset 0x184bcadf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 