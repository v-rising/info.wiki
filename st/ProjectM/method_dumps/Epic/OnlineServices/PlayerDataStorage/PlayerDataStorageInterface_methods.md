Type: PlayerDataStorageInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	Epic.OnlineServices.Result CopyFileMetadataAtIndex(Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataAtIndexOptions copyFileMetadataOptions, Epic.OnlineServices.PlayerDataStorage.FileMetadata& outMetadata)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataAtIndexOptionsInternal, Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataAtIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_CopyFileMetadataAtIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal, Epic.OnlineServices.PlayerDataStorage.FileMetadata>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_FileMetadata_Release(local8) //(IntPtr fileMetadata)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	Epic.OnlineServices.Result CopyFileMetadataByFilename(Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataByFilenameOptions copyFileMetadataOptions, Epic.OnlineServices.PlayerDataStorage.FileMetadata& outMetadata)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataByFilenameOptionsInternal, Epic.OnlineServices.PlayerDataStorage.CopyFileMetadataByFilenameOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_CopyFileMetadataByFilename()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal, Epic.OnlineServices.PlayerDataStorage.FileMetadata>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_FileMetadata_Release(local8) //(IntPtr fileMetadata)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	Epic.OnlineServices.Result DeleteCache(Epic.OnlineServices.PlayerDataStorage.DeleteCacheOptions options, System.Object clientData, Epic.OnlineServices.PlayerDataStorage.OnDeleteCacheCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.DeleteCacheOptionsInternal, Epic.OnlineServices.PlayerDataStorage.DeleteCacheOptions>()
		Epic.OnlineServices.PlayerDataStorage.OnDeleteCacheCompleteCallbackInternal onDeleteCacheCompleteCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnDeleteCacheCompleteCallbackInternal()
		ulong local8 = 0

		onDeleteCacheCompleteCallbackInternal..ctor(local8, {'OnDeleteCacheCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_DeleteCache(InnerHandle, local4, local4, onDeleteCacheCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDeleteCacheCompleteCallbackInternal completionCallback)
		System.Int32 local12 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return local12



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	System.Void DeleteFile(Epic.OnlineServices.PlayerDataStorage.DeleteFileOptions deleteOptions, System.Object clientData, Epic.OnlineServices.PlayerDataStorage.OnDeleteFileCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.DeleteFileOptionsInternal, Epic.OnlineServices.PlayerDataStorage.DeleteFileOptions>()
		Epic.OnlineServices.PlayerDataStorage.OnDeleteFileCompleteCallbackInternal onDeleteFileCompleteCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnDeleteFileCompleteCallbackInternal()
		ulong local8 = 0

		onDeleteFileCompleteCallbackInternal..ctor(local8, {'OnDeleteFileCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_DeleteFile(InnerHandle, local4, local4, onDeleteFileCompleteCallbackInternal) //(IntPtr handle, IntPtr deleteOptions, IntPtr clientData, OnDeleteFileCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	System.Void DuplicateFile(Epic.OnlineServices.PlayerDataStorage.DuplicateFileOptions duplicateOptions, System.Object clientData, Epic.OnlineServices.PlayerDataStorage.OnDuplicateFileCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.DuplicateFileOptionsInternal, Epic.OnlineServices.PlayerDataStorage.DuplicateFileOptions>()
		Epic.OnlineServices.PlayerDataStorage.OnDuplicateFileCompleteCallbackInternal onDuplicateFileCompleteCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnDuplicateFileCompleteCallbackInternal()
		ulong local8 = 0

		onDuplicateFileCompleteCallbackInternal..ctor(local8, {'OnDuplicateFileCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_DuplicateFile(InnerHandle, local4, local4, onDuplicateFileCompleteCallbackInternal) //(IntPtr handle, IntPtr duplicateOptions, IntPtr clientData, OnDuplicateFileCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	Epic.OnlineServices.Result GetFileMetadataCount(Epic.OnlineServices.PlayerDataStorage.GetFileMetadataCountOptions getFileMetadataCountOptions, System.Int32& outFileMetadataCount)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.GetFileMetadataCountOptionsInternal, Epic.OnlineServices.PlayerDataStorage.GetFileMetadataCountOptions>()

		System.Int32 default = Epic.OnlineServices.Helper.GetDefault<System.Int32>()
		outFileMetadataCount.m_value = default
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_GetFileMetadataCount(InnerHandle, local3, outFileMetadataCount) //(IntPtr handle, IntPtr getFileMetadataCountOptions, Int32& outFileMetadataCount)
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	System.Void QueryFile(Epic.OnlineServices.PlayerDataStorage.QueryFileOptions queryFileOptions, System.Object clientData, Epic.OnlineServices.PlayerDataStorage.OnQueryFileCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.QueryFileOptionsInternal, Epic.OnlineServices.PlayerDataStorage.QueryFileOptions>()
		Epic.OnlineServices.PlayerDataStorage.OnQueryFileCompleteCallbackInternal onQueryFileCompleteCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnQueryFileCompleteCallbackInternal()
		ulong local8 = 0

		onQueryFileCompleteCallbackInternal..ctor(local8, {'OnQueryFileCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_QueryFile(InnerHandle, local4, local4, onQueryFileCompleteCallbackInternal) //(IntPtr handle, IntPtr queryFileOptions, IntPtr clientData, OnQueryFileCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	System.Void QueryFileList(Epic.OnlineServices.PlayerDataStorage.QueryFileListOptions queryFileListOptions, System.Object clientData, Epic.OnlineServices.PlayerDataStorage.OnQueryFileListCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.QueryFileListOptionsInternal, Epic.OnlineServices.PlayerDataStorage.QueryFileListOptions>()
		Epic.OnlineServices.PlayerDataStorage.OnQueryFileListCompleteCallbackInternal onQueryFileListCompleteCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnQueryFileListCompleteCallbackInternal()
		ulong local8 = 0

		onQueryFileListCompleteCallbackInternal..ctor(local8, {'OnQueryFileListCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_QueryFileList(InnerHandle, local4, local4, onQueryFileListCompleteCallbackInternal) //(IntPtr handle, IntPtr queryFileListOptions, IntPtr clientData, OnQueryFileListCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageFileTransferRequest ReadFile(Epic.OnlineServices.PlayerDataStorage.ReadFileOptions readOptions, System.Object clientData, Epic.OnlineServices.PlayerDataStorage.OnReadFileCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal, Epic.OnlineServices.PlayerDataStorage.ReadFileOptions>()
		Epic.OnlineServices.PlayerDataStorage.OnReadFileCompleteCallbackInternal onReadFileCompleteCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnReadFileCompleteCallbackInternal()
		ulong local8 = 0

		onReadFileCompleteCallbackInternal..ctor(local8, {'OnReadFileCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Delegate[] local9 = new System.Delegate[4]
		Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback ReadFileDataCallback = readOptions.<ReadFileDataCallback>k__BackingField

		if (ReadFileDataCallback != 0)

		    if (local9 == 0)
                goto INSN_184A59DF3
            endif
		endif
        
		local9[0] = ReadFileDataCallback
		ulong local11 = 0

		Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal readFileDataCallback = Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.ReadFileDataCallback

		if (readFileDataCallback == 0)
            goto INSN_184A59CD9
        endif

		if (readFileDataCallback == 0)
            goto INSN_184A59E13
        endif

		INSN_184A59CD9:
		local9[1] = readFileDataCallback
		Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallback FileTransferProgressCallback = readOptions.<FileTransferProgressCallback>k__BackingField

		if (FileTransferProgressCallback == 0)
            goto INSN_184A59D13
        endif

		if (readFileDataCallback == 0)
            goto INSN_184A59E33
        endif

		INSN_184A59D13:
		local9[2] = FileTransferProgressCallback
		ulong local14 = 0

		Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal fileTransferProgressCallback = Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.FileTransferProgressCallback

		if (fileTransferProgressCallback == 0)
            goto INSN_184A59D53
        endif

		if (fileTransferProgressCallback == 0)
            goto INSN_184A59E53
        endif

		INSN_184A59D53:
		local9[3] = fileTransferProgressCallback

		Epic.OnlineServices.Helper.AddCallback(local4, clientData, completionCallback, onReadFileCompleteCallbackInternal, local9) //(IntPtr& clientDataAddress, Object clientData, Delegate publicDelegate, Delegate privateDelegate, Delegate[] structDelegates)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_ReadFile(InnerHandle, local4, local4, onReadFileCompleteCallbackInternal) //(IntPtr handle, IntPtr readOptions, IntPtr clientData, OnReadFileCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageFileTransferRequest>(intPtr, local4) //(IntPtr source, T& target)
		return local4
		throw new System.NullReferenceException()

		INSN_184A59DF3:

		INSN_184A59E13:

		INSN_184A59E33:

		INSN_184A59E53:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageFileTransferRequest WriteFile(Epic.OnlineServices.PlayerDataStorage.WriteFileOptions writeOptions, System.Object clientData, Epic.OnlineServices.PlayerDataStorage.OnWriteFileCompleteCallback completionCallback)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal, Epic.OnlineServices.PlayerDataStorage.WriteFileOptions>()
		Epic.OnlineServices.PlayerDataStorage.OnWriteFileCompleteCallbackInternal onWriteFileCompleteCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnWriteFileCompleteCallbackInternal()
		ulong local8 = 0

		onWriteFileCompleteCallbackInternal..ctor(local8, {'OnWriteFileCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Delegate[] local9 = new System.Delegate[4]
		Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallback WriteFileDataCallback = writeOptions.<WriteFileDataCallback>k__BackingField

		if (WriteFileDataCallback != 0)

		    if (local9 == 0)
                goto INSN_184A5A113
            endif
		endif
        
		local9[0] = WriteFileDataCallback
		ulong local11 = 0

		Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal writeFileDataCallback = Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.WriteFileDataCallback

		if (writeFileDataCallback == 0)
            goto INSN_184A59FF9
        endif

		if (writeFileDataCallback == 0)
            goto INSN_184A5A133
        endif

		INSN_184A59FF9:
		local9[1] = writeFileDataCallback
		Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallback FileTransferProgressCallback = writeOptions.<FileTransferProgressCallback>k__BackingField

		if (FileTransferProgressCallback == 0)
            goto INSN_184A5A033
        endif

		if (writeFileDataCallback == 0)
            goto INSN_184A5A153
        endif

		INSN_184A5A033:
		local9[2] = FileTransferProgressCallback
		ulong local14 = 0

		Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal fileTransferProgressCallback = Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.FileTransferProgressCallback

		if (fileTransferProgressCallback == 0)
            goto INSN_184A5A073
        endif

		if (fileTransferProgressCallback == 0)
            goto INSN_184A5A173
        endif

		INSN_184A5A073:
		local9[3] = fileTransferProgressCallback

		Epic.OnlineServices.Helper.AddCallback(local4, clientData, completionCallback, onWriteFileCompleteCallbackInternal, local9) //(IntPtr& clientDataAddress, Object clientData, Delegate publicDelegate, Delegate privateDelegate, Delegate[] structDelegates)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_PlayerDataStorage_WriteFile(InnerHandle, local4, local4, onWriteFileCompleteCallbackInternal) //(IntPtr handle, IntPtr writeOptions, IntPtr clientData, OnWriteFileCompleteCallbackInternal completionCallback)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageFileTransferRequest>(intPtr, local4) //(IntPtr source, T& target)
		return local4
		throw new System.NullReferenceException()

		INSN_184A5A113:

		INSN_184A5A133:

		INSN_184A5A153:

		INSN_184A5A173:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static System.Void OnDeleteCacheCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.PlayerDataStorage.OnDeleteCacheCompleteCallback, Epic.OnlineServices.PlayerDataStorage.DeleteCacheCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.DeleteCacheCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static System.Void OnDeleteFileCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.PlayerDataStorage.OnDeleteFileCompleteCallback, Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.DeleteFileCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static System.Void OnDuplicateFileCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.PlayerDataStorage.OnDuplicateFileCompleteCallback, Epic.OnlineServices.PlayerDataStorage.DuplicateFileCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.DuplicateFileCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static System.Void OnFileTransferProgressCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetStructCallback<Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallback, Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TDelegate& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo>(data, local1) //(IntPtr source, TPublic& target)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static System.Void OnQueryFileCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.PlayerDataStorage.OnQueryFileCompleteCallback, Epic.OnlineServices.PlayerDataStorage.QueryFileCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.QueryFileCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static System.Void OnQueryFileListCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.PlayerDataStorage.OnQueryFileListCompleteCallback, Epic.OnlineServices.PlayerDataStorage.QueryFileListCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.QueryFileListCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static System.Void OnReadFileCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.PlayerDataStorage.OnReadFileCompleteCallback, Epic.OnlineServices.PlayerDataStorage.ReadFileCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.ReadFileCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static Epic.OnlineServices.PlayerDataStorage.ReadResult OnReadFileDataCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetStructCallback<Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallback, Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TDelegate& callback, TCallbackInfo& callbackInfo)

		if (boolean == False)

		    Epic.OnlineServices.PlayerDataStorage.ReadResult default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.PlayerDataStorage.ReadResult>()
		    return default
		endif
        

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo>(data, local1) //(IntPtr source, TPublic& target)

		[instruction error - managed method being called is null]
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static System.Void OnWriteFileCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.PlayerDataStorage.OnWriteFileCompleteCallback, Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageInterface
	static Epic.OnlineServices.PlayerDataStorage.WriteResult OnWriteFileDataCallbackInternalImplementation(System.IntPtr data, System.IntPtr outDataBuffer, System.UInt32& outDataWritten)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetStructCallback<Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallback, Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo>(data, local3, local3) //(IntPtr callbackInfoAddress, TDelegate& callback, TCallbackInfo& callbackInfo)

		if (boolean == False)

		    Epic.OnlineServices.PlayerDataStorage.WriteResult default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.PlayerDataStorage.WriteResult>()
		    return default
		endif
        

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal, Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo>(data, local3) //(IntPtr source, TPublic& target)

		Epic.OnlineServices.PlayerDataStorage.WriteResult writeResult = local3.Invoke(local3, local3) //(WriteFileDataCallbackInfo data, Byte[]& outDataBuffer)
		System.Int32 local9 = writeResult.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalCopy()
		return local9
		throw new System.NullReferenceException()


