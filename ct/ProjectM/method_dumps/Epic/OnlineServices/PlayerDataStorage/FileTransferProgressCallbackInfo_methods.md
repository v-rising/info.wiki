Type: FileTransferProgressCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.String get_Filename()
		System.String Filename = this.<Filename>k__BackingField
		return Filename



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Void set_Filename(System.String value)
		this.<Filename>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.UInt32 get_BytesTransferred()
		System.UInt32 BytesTransferred = this.<BytesTransferred>k__BackingField
		return BytesTransferred



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Void set_BytesTransferred(System.UInt32 value)
		this.<BytesTransferred>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.UInt32 get_TotalFileSizeBytes()
		System.UInt32 TotalFileSizeBytes = this.<TotalFileSizeBytes>k__BackingField
		return TotalFileSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Void set_TotalFileSizeBytes(System.UInt32 value)
		this.<TotalFileSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Filename>k__BackingField = other

		    T value4 = .Value
		      = .

		    T value5 = .Value
		      = .
		    this.<TotalFileSizeBytes>k__BackingField = value5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182261B9B
            endif
		endif
        

		this.Set()
		return

		INSN_182261B9B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


