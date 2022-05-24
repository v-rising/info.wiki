Type: SubmitSnapshotCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.UInt32 get_SnapshotId()
		System.UInt32 SnapshotId = this.<SnapshotId>k__BackingField
		return SnapshotId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.Void set_SnapshotId(System.UInt32 value)
		this.<SnapshotId>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		    this.<SnapshotId>k__BackingField = constant12

		    T value3 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184BB7BE7
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		this.<SnapshotId>k__BackingField = constant21

		T value3 = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = SubmitSnapshotCallbackInfoInternal
		return

		INSN_184BB7BE7:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


