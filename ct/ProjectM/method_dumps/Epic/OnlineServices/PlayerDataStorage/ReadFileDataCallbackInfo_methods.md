Type: ReadFileDataCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.String get_Filename()
		System.String Filename = this.<Filename>k__BackingField
		return Filename



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void set_Filename(System.String value)
		this.<Filename>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.UInt32 get_TotalFileSizeBytes()
		System.UInt32 TotalFileSizeBytes = this.<TotalFileSizeBytes>k__BackingField
		return TotalFileSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void set_TotalFileSizeBytes(System.UInt32 value)
		this.<TotalFileSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Boolean get_IsLastChunk()
		System.Boolean IsLastChunk = this.<IsLastChunk>k__BackingField
		return IsLastChunk



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void set_IsLastChunk(System.Boolean value)
		this.<IsLastChunk>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Byte[] get_DataChunk()
		System.Byte[] DataChunk = this.<DataChunk>k__BackingField
		return DataChunk



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void set_DataChunk(System.Byte[] value)
		this.<DataChunk>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Filename>k__BackingField = other

		    T value4 = .Value
		      = .

		    T value5 = .Value
		      = .
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsLastChunk>k__BackingField = boolean4

		    T value6 = .Value
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()
		    this.<DataChunk>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1825B7653
            endif
		endif
        

		this.Set()
		return

		INSN_1825B7653:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


