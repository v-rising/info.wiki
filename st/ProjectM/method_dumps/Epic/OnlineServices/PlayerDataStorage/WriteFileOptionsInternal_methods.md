Type: WriteFileOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal
	System.Void set_Filename(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal
	System.Void set_ChunkLengthBytes(System.UInt32 value)
		this.m_ChunkLengthBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal
	static Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal get_WriteFileDataCallback()
		Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal onWriteFileDataCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal()
		ulong local2 = 0

		onWriteFileDataCallbackInternal..ctor(local2, {'OnWriteFileDataCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.s_WriteFileDataCallback = onWriteFileDataCallbackInternal
		Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal s_WriteFileDataCallback = Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.s_WriteFileDataCallback
		return s_WriteFileDataCallback



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal
	static Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal get_FileTransferProgressCallback()
		Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal onFileTransferProgressCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal()
		ulong local2 = 0

		onFileTransferProgressCallbackInternal..ctor(local2, {'OnFileTransferProgressCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.s_WriteFileDataCallback = onFileTransferProgressCallbackInternal
		Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal s_FileTransferProgressCallback = Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.s_FileTransferProgressCallback
		return s_FileTransferProgressCallback



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal
	System.Void Set(Epic.OnlineServices.PlayerDataStorage.WriteFileOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 ChunkLengthBytes = other.<ChunkLengthBytes>k__BackingField
		    ulong local9 = 0
		    this.m_ChunkLengthBytes = ChunkLengthBytes

		    if (other.<WriteFileDataCallback>k__BackingField != local9)
		        Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal onWriteFileDataCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal()
		        ulong local12 = 0

		        onWriteFileDataCallbackInternal..ctor(local12, {'OnWriteFileDataCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.s_WriteFileDataCallback = onWriteFileDataCallbackInternal
		        Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal s_WriteFileDataCallback = Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.s_WriteFileDataCallback

		        System.IntPtr functionPointerForDelegate = System.Runtime.InteropServices.Marshal.GetFunctionPointerForDelegate<Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal>(s_WriteFileDataCallback) //(TDelegate d)
		    else
		    endif
            
		    this.m_WriteFileDataCallback = local9

		    if (other.<FileTransferProgressCallback>k__BackingField == local9)
                goto INSN_184A74AF1
            endif
		    Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal onFileTransferProgressCallbackInternal = new Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal()
		    ulong local17 = 0

		    onFileTransferProgressCallbackInternal..ctor(local17, {'OnFileTransferProgressCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.s_WriteFileDataCallback = onFileTransferProgressCallbackInternal
		    Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal s_FileTransferProgressCallback = Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal.s_FileTransferProgressCallback

		    System.IntPtr functionPointerForDelegate2 = System.Runtime.InteropServices.Marshal.GetFunctionPointerForDelegate<Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal>(s_FileTransferProgressCallback) //(TDelegate d)

		    INSN_184A74AF1:
		    this.m_FileTransferProgressCallback = functionPointerForDelegate2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


