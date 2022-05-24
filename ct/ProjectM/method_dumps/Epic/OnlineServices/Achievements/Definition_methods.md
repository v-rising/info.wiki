Type: Definition


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_AchievementId()
		System.String AchievementId = this.<AchievementId>k__BackingField
		return AchievementId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_AchievementId(System.String value)
		this.<AchievementId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_DisplayName()
		System.String DisplayName = this.<DisplayName>k__BackingField
		return DisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_DisplayName(System.String value)
		this.<DisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_Description()
		System.String Description = this.<Description>k__BackingField
		return Description



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_Description(System.String value)
		this.<Description>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_LockedDisplayName()
		System.String LockedDisplayName = this.<LockedDisplayName>k__BackingField
		return LockedDisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_LockedDisplayName(System.String value)
		this.<LockedDisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_LockedDescription()
		System.String LockedDescription = this.<LockedDescription>k__BackingField
		return LockedDescription



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_LockedDescription(System.String value)
		this.<LockedDescription>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_HiddenDescription()
		System.String HiddenDescription = this.<HiddenDescription>k__BackingField
		return HiddenDescription



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_HiddenDescription(System.String value)
		this.<HiddenDescription>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_CompletionDescription()
		System.String CompletionDescription = this.<CompletionDescription>k__BackingField
		return CompletionDescription



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_CompletionDescription(System.String value)
		this.<CompletionDescription>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_UnlockedIconId()
		System.String UnlockedIconId = this.<UnlockedIconId>k__BackingField
		return UnlockedIconId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_UnlockedIconId(System.String value)
		this.<UnlockedIconId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.String get_LockedIconId()
		System.String LockedIconId = this.<LockedIconId>k__BackingField
		return LockedIconId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_LockedIconId(System.String value)
		this.<LockedIconId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Boolean get_IsHidden()
		System.Boolean IsHidden = this.<IsHidden>k__BackingField
		return IsHidden



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_IsHidden(System.Boolean value)
		this.<IsHidden>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	Epic.OnlineServices.Achievements.StatThresholds[] get_StatThresholds()
		Epic.OnlineServices.Achievements.StatThresholds[] StatThresholds = this.<StatThresholds>k__BackingField
		return StatThresholds



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void set_StatThresholds(Epic.OnlineServices.Achievements.StatThresholds[] value)
		this.<StatThresholds>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.DefinitionInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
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
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DisplayName>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Description>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LockedDisplayName>k__BackingField = other

		    T value5 = .Value
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LockedDescription>k__BackingField = other

		    T value6 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<HiddenDescription>k__BackingField = other

		    T value7 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<CompletionDescription>k__BackingField = other

		    T value8 = .Value
		      = .
		      = .

		    System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UnlockedIconId>k__BackingField = other

		    T value9 = .Value
		      = .
		      = .

		    System.Boolean boolean9 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LockedIconId>k__BackingField = other

		    T value10 = .Value
		      = .

		    System.Boolean boolean10 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsHidden>k__BackingField = boolean10

		    T value11 = .Value
		      = .

		    System.Boolean boolean11 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.StatThresholdsInternal, Epic.OnlineServices.Achievements.StatThresholds>()
		    this.<StatThresholds>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182425E86
            endif
		endif
        

		this.Set()
		return

		INSN_182425E86:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.Definition
	System.Void .ctor()

		base..ctor()
		return


