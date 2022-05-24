Type: ReadFileOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal
	System.Void set_Filename(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal
	System.Void set_ReadChunkLengthBytes(System.UInt32 value)
		this.m_ReadChunkLengthBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal
	static Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal get_ReadFileDataCallback()
		Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal onReadFileDataCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal()
		ulong local2 = 0

		onReadFileDataCallbackInternal..ctor(local2, {'OnReadFileDataCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.s_ReadFileDataCallback = onReadFileDataCallbackInternal
		Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal s_ReadFileDataCallback = Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.s_ReadFileDataCallback
		return s_ReadFileDataCallback



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal
	static Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal get_FileTransferProgressCallback()
		Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal onFileTransferProgressCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal()
		ulong local2 = 0

		onFileTransferProgressCallbackInternal..ctor(local2, {'OnFileTransferProgressCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.s_ReadFileDataCallback = onFileTransferProgressCallbackInternal
		Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal s_FileTransferProgressCallback = Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.s_FileTransferProgressCallback
		return s_FileTransferProgressCallback



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal
	System.Void Set(Epic.OnlineServices.PlayerDataStorage.ReadFileOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 ReadChunkLengthBytes = other.<ReadChunkLengthBytes>k__BackingField
		    ulong local9 = 0
		    this.m_ReadChunkLengthBytes = ReadChunkLengthBytes

		    if (other.<ReadFileDataCallback>k__BackingField != local9)
		        Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal onReadFileDataCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal()
		        ulong local12 = 0

		        onReadFileDataCallbackInternal..ctor(local12, {'OnReadFileDataCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.s_ReadFileDataCallback = onReadFileDataCallbackInternal
		        Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal s_ReadFileDataCallback = Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.s_ReadFileDataCallback

		        System.IntPtr functionPointerForDelegate = System.Runtime.InteropServices.Marshal.GetFunctionPointerForDelegate<Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal>(s_ReadFileDataCallback) //(TDelegate d)
		    else
		    endif
            
		    this.m_ReadFileDataCallback = local9

		    if (other.<FileTransferProgressCallback>k__BackingField == local9)
                goto INSN_1825B8141
            endif
		    Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal onFileTransferProgressCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal()
		    ulong local17 = 0

		    onFileTransferProgressCallbackInternal..ctor(local17, {'OnFileTransferProgressCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.s_ReadFileDataCallback = onFileTransferProgressCallbackInternal
		    Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal s_FileTransferProgressCallback = Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal.s_FileTransferProgressCallback

		    System.IntPtr functionPointerForDelegate2 = System.Runtime.InteropServices.Marshal.GetFunctionPointerForDelegate<Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal>(s_FileTransferProgressCallback) //(TDelegate d)

		    INSN_1825B8141:
		    this.m_FileTransferProgressCallback = functionPointerForDelegate2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


