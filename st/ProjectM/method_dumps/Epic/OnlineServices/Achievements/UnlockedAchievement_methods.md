Type: UnlockedAchievement


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievement
	System.String get_AchievementId()
		System.String AchievementId = this.<AchievementId>k__BackingField
		return AchievementId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievement
	System.Void set_AchievementId(System.String value)
		this.<AchievementId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievement
	System.Nullable`1<System.DateTimeOffset> get_UnlockTime()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievement
	System.Void set_UnlockTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<UnlockTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievement
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.UnlockedAchievementInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AchievementId>k__BackingField = local4

		    T value2 = .Value
		    ulong local8 = 0

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UnlockTime>k__BackingField = local8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievement
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18478F2C2
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<AchievementId>k__BackingField = UnlockedAchievementInternal

		T value2 = .Value
		ulong local6 = 0

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<UnlockTime>k__BackingField = constant21
		return

		INSN_18478F2C2:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievement
	System.Void .ctor()

		base..ctor()
		return


