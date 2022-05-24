Type: PlayerAchievement


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.String get_AchievementId()
		System.String AchievementId = this.<AchievementId>k__BackingField
		return AchievementId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void set_AchievementId(System.String value)
		this.<AchievementId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Double get_Progress()
		return 



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void set_Progress(System.Double value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Nullable`1<System.DateTimeOffset> get_UnlockTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void set_UnlockTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<UnlockTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	Epic.OnlineServices.Achievements.PlayerStatInfo[] get_StatInfo()
		Epic.OnlineServices.Achievements.PlayerStatInfo[] StatInfo = this.<StatInfo>k__BackingField
		return StatInfo



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void set_StatInfo(Epic.OnlineServices.Achievements.PlayerStatInfo[] value)
		this.<StatInfo>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.String get_DisplayName()
		System.String DisplayName = this.<DisplayName>k__BackingField
		return DisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void set_DisplayName(System.String value)
		this.<DisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.String get_Description()
		System.String Description = this.<Description>k__BackingField
		return Description



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void set_Description(System.String value)
		this.<Description>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.String get_IconURL()
		System.String IconURL = this.<IconURL>k__BackingField
		return IconURL



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void set_IconURL(System.String value)
		this.<IconURL>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.String get_FlavorText()
		System.String FlavorText = this.<FlavorText>k__BackingField
		return FlavorText



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void set_FlavorText(System.String value)
		this.<FlavorText>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.PlayerAchievementInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .
		      = .
		      = .
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AchievementId>k__BackingField = other

		    T value2 = .Value
		      = .

		    T value3 = .Value
		      = .
		      = .
		      = .
		      = .
		    ulong local8 = 0

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UnlockTime>k__BackingField = constant10

		    T value4 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.PlayerStatInfoInternal, Epic.OnlineServices.Achievements.PlayerStatInfo>()
		    this.<StatInfo>k__BackingField = other

		    T value5 = .Value
		      = .
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DisplayName>k__BackingField = other

		    T value6 = .Value
		      = .
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Description>k__BackingField = other

		    T value7 = .Value
		      = .

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IconURL>k__BackingField = other

		    T value8 = .Value
		      = .

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<FlavorText>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A58922
            endif
		endif
        

		this.Set()
		return

		INSN_184A58922:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerAchievement
	System.Void .ctor()

		base..ctor()
		return


