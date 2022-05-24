Type: OnQueryPlayerAchievementsCompleteCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	Epic.OnlineServices.ProductUserId get_UserId()
		Epic.OnlineServices.ProductUserId UserId = this.<UserId>k__BackingField
		return UserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)
		this.<UserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local5

		    T value3 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<UserId>k__BackingField = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_181A23FAE
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnQueryPlayerAchievementsCompleteCallbackInfoInternal

		T value3 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<UserId>k__BackingField = OnQueryPlayerAchievementsCompleteCallbackInfoInternal
		return

		INSN_181A23FAE:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


