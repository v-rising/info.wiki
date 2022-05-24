Type: OnUnlockAchievementsCompleteCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	Epic.OnlineServices.ProductUserId get_UserId()
		Epic.OnlineServices.ProductUserId UserId = this.<UserId>k__BackingField
		return UserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)
		this.<UserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.UInt32 get_AchievementsCount()
		System.UInt32 AchievementsCount = this.<AchievementsCount>k__BackingField
		return AchievementsCount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Void set_AchievementsCount(System.UInt32 value)
		this.<AchievementsCount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local6

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<UserId>k__BackingField = local11

		    T value4 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_181A26371
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		  = .
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnUnlockAchievementsCompleteCallbackInfoInternal

		T value3 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<UserId>k__BackingField = OnUnlockAchievementsCompleteCallbackInfoInternal

		T value4 = .Value
		  = .
		return

		INSN_181A26371:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


