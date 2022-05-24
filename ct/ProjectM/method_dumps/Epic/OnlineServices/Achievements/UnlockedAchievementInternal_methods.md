Type: UnlockedAchievementInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal
	System.String get_AchievementId()
		System.IntPtr m_AchievementId = this.m_AchievementId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal
	System.Void set_AchievementId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal
	System.Nullable`1<System.DateTimeOffset> get_UnlockTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ApiVersion = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal
	System.Void set_UnlockTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal
	System.Void Set(Epic.OnlineServices.Achievements.UnlockedAchievement other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.DateTimeOffset> UnlockTime = other.<UnlockTime>k__BackingField

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other != 0)
            goto INSN_181DCB015
        endif

		INSN_181DCB015:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


