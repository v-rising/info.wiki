Type: PlayerAchievementInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.String get_AchievementId()
		System.IntPtr m_AchievementId = this.m_AchievementId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void set_AchievementId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Double get_Progress()
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void set_Progress(System.Double value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Nullable`1<System.DateTimeOffset> get_UnlockTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ApiVersion = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void set_UnlockTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	Epic.OnlineServices.Achievements.PlayerStatInfo[] get_StatInfo()
		System.IntPtr m_StatInfo = this.m_StatInfo

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.PlayerStatInfoInternal, Epic.OnlineServices.Achievements.PlayerStatInfo>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void set_StatInfo(Epic.OnlineServices.Achievements.PlayerStatInfo[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.PlayerStatInfoInternal, Epic.OnlineServices.Achievements.PlayerStatInfo>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.String get_DisplayName()
		System.IntPtr m_DisplayName = this.m_DisplayName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void set_DisplayName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.String get_Description()
		System.IntPtr m_Description = this.m_Description

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void set_Description(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.String get_IconURL()
		System.IntPtr m_IconURL = this.m_IconURL

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void set_IconURL(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.String get_FlavorText()
		System.IntPtr m_FlavorText = this.m_FlavorText

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void set_FlavorText(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void Set(Epic.OnlineServices.Achievements.PlayerAchievement other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Double Progress = other.<Progress>k__BackingField
		    this.m_Progress = Progress
		    System.Nullable`1<System.DateTimeOffset> UnlockTime = other.<UnlockTime>k__BackingField

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Achievements.PlayerStatInfo[] StatInfo = other.<StatInfo>k__BackingField

		    this.StatInfo = StatInfo

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


