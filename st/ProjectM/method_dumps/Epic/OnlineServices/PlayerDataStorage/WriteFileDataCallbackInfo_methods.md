Type: WriteFileDataCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.String get_Filename()
		System.String Filename = this.<Filename>k__BackingField
		return Filename



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Void set_Filename(System.String value)
		this.<Filename>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.UInt32 get_DataBufferLengthBytes()
		System.UInt32 DataBufferLengthBytes = this.<DataBufferLengthBytes>k__BackingField
		return DataBufferLengthBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Void set_DataBufferLengthBytes(System.UInt32 value)
		this.<DataBufferLengthBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = local9

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Filename>k__BackingField = local12

		    T value4 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A7458B
            endif
		endif
        

		this.Set()
		return

		INSN_184A7458B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


