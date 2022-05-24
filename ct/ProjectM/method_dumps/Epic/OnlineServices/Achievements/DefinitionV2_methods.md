Type: DefinitionV2


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.String get_AchievementId()
		System.String AchievementId = this.<AchievementId>k__BackingField
		return AchievementId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_AchievementId(System.String value)
		this.<AchievementId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.String get_UnlockedDisplayName()
		System.String UnlockedDisplayName = this.<UnlockedDisplayName>k__BackingField
		return UnlockedDisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_UnlockedDisplayName(System.String value)
		this.<UnlockedDisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.String get_UnlockedDescription()
		System.String UnlockedDescription = this.<UnlockedDescription>k__BackingField
		return UnlockedDescription



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_UnlockedDescription(System.String value)
		this.<UnlockedDescription>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.String get_LockedDisplayName()
		System.String LockedDisplayName = this.<LockedDisplayName>k__BackingField
		return LockedDisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_LockedDisplayName(System.String value)
		this.<LockedDisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.String get_LockedDescription()
		System.String LockedDescription = this.<LockedDescription>k__BackingField
		return LockedDescription



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_LockedDescription(System.String value)
		this.<LockedDescription>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.String get_FlavorText()
		System.String FlavorText = this.<FlavorText>k__BackingField
		return FlavorText



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_FlavorText(System.String value)
		this.<FlavorText>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.String get_UnlockedIconURL()
		System.String UnlockedIconURL = this.<UnlockedIconURL>k__BackingField
		return UnlockedIconURL



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_UnlockedIconURL(System.String value)
		this.<UnlockedIconURL>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.String get_LockedIconURL()
		System.String LockedIconURL = this.<LockedIconURL>k__BackingField
		return LockedIconURL



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_LockedIconURL(System.String value)
		this.<LockedIconURL>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Boolean get_IsHidden()
		System.Boolean IsHidden = this.<IsHidden>k__BackingField
		return IsHidden



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_IsHidden(System.Boolean value)
		this.<IsHidden>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	Epic.OnlineServices.Achievements.StatThresholds[] get_StatThresholds()
		Epic.OnlineServices.Achievements.StatThresholds[] StatThresholds = this.<StatThresholds>k__BackingField
		return StatThresholds



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void set_StatThresholds(Epic.OnlineServices.Achievements.StatThresholds[] value)
		this.<StatThresholds>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.DefinitionV2Internal> other)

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
		      = .
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UnlockedDisplayName>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UnlockedDescription>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LockedDisplayName>k__BackingField = other

		    T value5 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LockedDescription>k__BackingField = other

		    T value6 = .Value
		      = .
		      = .

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<FlavorText>k__BackingField = other

		    T value7 = .Value
		      = .
		      = .

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UnlockedIconURL>k__BackingField = other

		    T value8 = .Value
		      = .

		    System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LockedIconURL>k__BackingField = other

		    T value9 = .Value
		      = .

		    System.Boolean boolean9 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsHidden>k__BackingField = boolean9

		    T value10 = .Value
		      = .

		    System.Boolean boolean10 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.StatThresholdsInternal, Epic.OnlineServices.Achievements.StatThresholds>()
		    this.<StatThresholds>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182424D60
            endif
		endif
        

		this.Set()
		return

		INSN_182424D60:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2
	System.Void .ctor()

		base..ctor()
		return


