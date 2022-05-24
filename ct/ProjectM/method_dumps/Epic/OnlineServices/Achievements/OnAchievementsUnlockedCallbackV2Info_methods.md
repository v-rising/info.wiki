Type: OnAchievementsUnlockedCallbackV2Info


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	Epic.OnlineServices.ProductUserId get_UserId()
		Epic.OnlineServices.ProductUserId UserId = this.<UserId>k__BackingField
		return UserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)
		this.<UserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.String get_AchievementId()
		System.String AchievementId = this.<AchievementId>k__BackingField
		return AchievementId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Void set_AchievementId(System.String value)
		this.<AchievementId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Nullable`1<System.DateTimeOffset> get_UnlockTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Void set_UnlockTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<UnlockTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2InfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<UserId>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AchievementId>k__BackingField = other

		    T value4 = .Value
		      = .
		    ulong local11 = 0

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UnlockTime>k__BackingField = constant20
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_183654EFB
            endif
		endif
        

		this.Set()
		return

		INSN_183654EFB:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info
	System.Void .ctor()

		base..ctor()
		return


