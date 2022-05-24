Type: OnAchievementsUnlockedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	Epic.OnlineServices.ProductUserId get_UserId()
		Epic.OnlineServices.ProductUserId UserId = this.<UserId>k__BackingField
		return UserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)
		this.<UserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.String[] get_AchievementIds()
		System.String[] AchievementIds = this.<AchievementIds>k__BackingField
		return AchievementIds



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.Void set_AchievementIds(System.String[] value)
		this.<AchievementIds>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<UserId>k__BackingField = local9

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<System.String>()
		    this.<AchievementIds>k__BackingField = local12
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184D2114B
            endif
		endif
        

		this.Set()
		return

		INSN_184D2114B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


