Type: AudioDevicesChangedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfoInternal> other)

		if ( != 0)

		    Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfoInternal value = other.Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local3
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18493FF86
            endif
		endif
        

		Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfoInternal value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = get_Value
		return

		INSN_18493FF86:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


