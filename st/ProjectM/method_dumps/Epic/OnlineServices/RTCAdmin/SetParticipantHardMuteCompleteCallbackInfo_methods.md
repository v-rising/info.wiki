Type: SetParticipantHardMuteCompleteCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1848D7D09
            endif
		endif
        

		T value = .Value

		T value2 = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = SetParticipantHardMuteCompleteCallbackInfoInternal
		return

		INSN_1848D7D09:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


