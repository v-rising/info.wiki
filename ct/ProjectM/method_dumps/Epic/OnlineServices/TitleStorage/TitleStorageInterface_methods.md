Type: TitleStorageInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	Epic.OnlineServices.Result CopyFileMetadataAtIndex(Epic.OnlineServices.TitleStorage.CopyFileMetadataAtIndexOptions options, Epic.OnlineServices.TitleStorage.FileMetadata& outMetadata)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.TitleStorage.CopyFileMetadataAtIndexOptionsInternal, Epic.OnlineServices.TitleStorage.CopyFileMetadataAtIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_TitleStorage_CopyFileMetadataAtIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.TitleStorage.FileMetadataInternal, Epic.OnlineServices.TitleStorage.FileMetadata>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_TitleStorage_FileMetadata_Release(local8) //(IntPtr fileMetadata)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	Epic.OnlineServices.Result CopyFileMetadataByFilename(Epic.OnlineServices.TitleStorage.CopyFileMetadataByFilenameOptions options, Epic.OnlineServices.TitleStorage.FileMetadata& outMetadata)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.TitleStorage.CopyFileMetadataByFilenameOptionsInternal, Epic.OnlineServices.TitleStorage.CopyFileMetadataByFilenameOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_TitleStorage_CopyFileMetadataByFilename()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.TitleStorage.FileMetadataInternal, Epic.OnlineServices.TitleStorage.FileMetadata>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_TitleStorage_FileMetadata_Release(local8) //(IntPtr fileMetadata)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	Epic.OnlineServices.Result DeleteCache(Epic.OnlineServices.TitleStorage.DeleteCacheOptions options, System.Object clientData, Epic.OnlineServices.TitleStorage.OnDeleteCacheCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.TitleStorage.DeleteCacheOptionsInternal, Epic.OnlineServices.TitleStorage.DeleteCacheOptions>()
		Epic.OnlineServices.TitleStorage.OnDeleteCacheCompleteCallbackInternal onDeleteCacheCompleteCallbackInternal = new Epic.OnlineServices.TitleStorage.OnDeleteCacheCompleteCallbackInternal()
		ulong local8 = 0

		onDeleteCacheCompleteCallbackInternal..ctor(local8, {'OnDeleteCacheCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_TitleStorage_DeleteCache(InnerHandle, local4, local4, onDeleteCacheCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDeleteCacheCompleteCallbackInternal completionCallback)
		System.Int32 local12 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return local12



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	System.UInt32 GetFileMetadataCount(Epic.OnlineServices.TitleStorage.GetFileMetadataCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.TitleStorage.GetFileMetadataCountOptionsInternal, Epic.OnlineServices.TitleStorage.GetFileMetadataCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_TitleStorage_GetFileMetadataCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	System.Void QueryFile(Epic.OnlineServices.TitleStorage.QueryFileOptions options, System.Object clientData, Epic.OnlineServices.TitleStorage.OnQueryFileCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.TitleStorage.QueryFileOptionsInternal, Epic.OnlineServices.TitleStorage.QueryFileOptions>()
		Epic.OnlineServices.TitleStorage.OnQueryFileCompleteCallbackInternal onQueryFileCompleteCallbackInternal = new Epic.OnlineServices.TitleStorage.OnQueryFileCompleteCallbackInternal()
		ulong local8 = 0

		onQueryFileCompleteCallbackInternal..ctor(local8, {'OnQueryFileCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_TitleStorage_QueryFile(InnerHandle, local4, local4, onQueryFileCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryFileCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	System.Void QueryFileList(Epic.OnlineServices.TitleStorage.QueryFileListOptions options, System.Object clientData, Epic.OnlineServices.TitleStorage.OnQueryFileListCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.TitleStorage.QueryFileListOptionsInternal, Epic.OnlineServices.TitleStorage.QueryFileListOptions>()
		Epic.OnlineServices.TitleStorage.OnQueryFileListCompleteCallbackInternal onQueryFileListCompleteCallbackInternal = new Epic.OnlineServices.TitleStorage.OnQueryFileListCompleteCallbackInternal()
		ulong local8 = 0

		onQueryFileListCompleteCallbackInternal..ctor(local8, {'OnQueryFileListCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_TitleStorage_QueryFileList(InnerHandle, local4, local4, onQueryFileListCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryFileListCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest ReadFile(Epic.OnlineServices.TitleStorage.ReadFileOptions options, System.Object clientData, Epic.OnlineServices.TitleStorage.OnReadFileCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.TitleStorage.ReadFileOptionsInternal, Epic.OnlineServices.TitleStorage.ReadFileOptions>()
		Epic.OnlineServices.TitleStorage.OnReadFileCompleteCallbackInternal onReadFileCompleteCallbackInternal = new Epic.OnlineServices.TitleStorage.OnReadFileCompleteCallbackInternal()
		ulong local8 = 0

		onReadFileCompleteCallbackInternal..ctor(local8, {'OnReadFileCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Delegate[] local9 = new System.Delegate[4]
		Epic.OnlineServices.TitleStorage.OnReadFileDataCallback ReadFileDataCallback = options.<ReadFileDataCallback>k__BackingField

		if (ReadFileDataCallback != 0)

		    if (local9 == 0)
                goto INSN_182C38A83
            endif
		endif
        
		local9[0] = ReadFileDataCallback
		ulong local11 = 0

		Epic.OnlineServices.TitleStorage.OnReadFileDataCallbackInternal readFileDataCallback = Epic.OnlineServices.TitleStorage.ReadFileOptionsInternal.ReadFileDataCallback

		if (readFileDataCallback == 0)
            goto INSN_182C38969
        endif

		if (readFileDataCallback == 0)
            goto INSN_182C38AA3
        endif

		INSN_182C38969:
		local9[1] = readFileDataCallback
		Epic.OnlineServices.TitleStorage.OnFileTransferProgressCallback FileTransferProgressCallback = options.<FileTransferProgressCallback>k__BackingField

		if (FileTransferProgressCallback == 0)
            goto INSN_182C389A3
        endif

		if (readFileDataCallback == 0)
            goto INSN_182C38AC3
        endif

		INSN_182C389A3:
		local9[2] = FileTransferProgressCallback
		ulong local14 = 0

		Epic.OnlineServices.TitleStorage.OnFileTransferProgressCallbackInternal fileTransferProgressCallback = Epic.OnlineServices.TitleStorage.ReadFileOptionsInternal.FileTransferProgressCallback

		if (fileTransferProgressCallback == 0)
            goto INSN_182C389E3
        endif

		if (fileTransferProgressCallback == 0)
            goto INSN_182C38AE3
        endif

		INSN_182C389E3:
		local9[3] = fileTransferProgressCallback

		Epic.OnlineServices.Helper.AddCallback(local4, clientData, completionCallback, onReadFileCompleteCallbackInternal, local9) //(IntPtr& clientDataAddress, Object clientData, Delegate publicDelegate, Delegate privateDelegate, Delegate[] structDelegates)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_TitleStorage_ReadFile(InnerHandle, local4, local4, onReadFileCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnReadFileCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest>(intPtr, local4) //(IntPtr source, T& target)
		return local4
		throw new System.NullReferenceException()

		INSN_182C38A83:

		INSN_182C38AA3:

		INSN_182C38AC3:

		INSN_182C38AE3:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	static System.Void OnDeleteCacheCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.TitleStorage.OnDeleteCacheCompleteCallback, Epic.OnlineServices.TitleStorage.DeleteCacheCallbackInfoInternal, Epic.OnlineServices.TitleStorage.DeleteCacheCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	static System.Void OnFileTransferProgressCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetStructCallback<Epic.OnlineServices.TitleStorage.OnFileTransferProgressCallback, Epic.OnlineServices.TitleStorage.FileTransferProgressCallbackInfoInternal, Epic.OnlineServices.TitleStorage.FileTransferProgressCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TDelegate& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.TitleStorage.FileTransferProgressCallbackInfoInternal, Epic.OnlineServices.TitleStorage.FileTransferProgressCallbackInfo>(data, local1) //(IntPtr source, TPublic& target)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	static System.Void OnQueryFileCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.TitleStorage.OnQueryFileCompleteCallback, Epic.OnlineServices.TitleStorage.QueryFileCallbackInfoInternal, Epic.OnlineServices.TitleStorage.QueryFileCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	static System.Void OnQueryFileListCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.TitleStorage.OnQueryFileListCompleteCallback, Epic.OnlineServices.TitleStorage.QueryFileListCallbackInfoInternal, Epic.OnlineServices.TitleStorage.QueryFileListCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	static System.Void OnReadFileCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.TitleStorage.OnReadFileCompleteCallback, Epic.OnlineServices.TitleStorage.ReadFileCallbackInfoInternal, Epic.OnlineServices.TitleStorage.ReadFileCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageInterface
	static Epic.OnlineServices.TitleStorage.ReadResult OnReadFileDataCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetStructCallback<Epic.OnlineServices.TitleStorage.OnReadFileDataCallback, Epic.OnlineServices.TitleStorage.ReadFileDataCallbackInfoInternal, Epic.OnlineServices.TitleStorage.ReadFileDataCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TDelegate& callback, TCallbackInfo& callbackInfo)

		if (boolean == False)

		    Epic.OnlineServices.TitleStorage.ReadResult default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.TitleStorage.ReadResult>()
		    return default
		endif
        

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.TitleStorage.ReadFileDataCallbackInfoInternal, Epic.OnlineServices.TitleStorage.ReadFileDataCallbackInfo>(data, local1) //(IntPtr source, TPublic& target)

		[instruction error - managed method being called is null]
		return boolean2
		throw new System.NullReferenceException()


