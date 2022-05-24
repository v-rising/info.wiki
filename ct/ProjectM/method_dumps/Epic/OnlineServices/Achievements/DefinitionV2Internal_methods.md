Type: DefinitionV2Internal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.String get_AchievementId()
		System.IntPtr m_AchievementId = this.m_AchievementId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_AchievementId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.String get_UnlockedDisplayName()
		System.IntPtr m_UnlockedDisplayName = this.m_UnlockedDisplayName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_UnlockedDisplayName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.String get_UnlockedDescription()
		System.IntPtr m_UnlockedDescription = this.m_UnlockedDescription

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_UnlockedDescription(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.String get_LockedDisplayName()
		System.IntPtr m_LockedDisplayName = this.m_LockedDisplayName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_LockedDisplayName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.String get_LockedDescription()
		System.IntPtr m_LockedDescription = this.m_LockedDescription

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_LockedDescription(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.String get_FlavorText()
		System.IntPtr m_FlavorText = this.m_FlavorText

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_FlavorText(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.String get_UnlockedIconURL()
		System.IntPtr m_UnlockedIconURL = this.m_UnlockedIconURL

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_UnlockedIconURL(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.String get_LockedIconURL()
		System.IntPtr m_LockedIconURL = this.m_LockedIconURL

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_LockedIconURL(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Boolean get_IsHidden()
		System.Int32 m_IsHidden = this.m_IsHidden

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_IsHidden(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	Epic.OnlineServices.Achievements.StatThresholds[] get_StatThresholds()
		System.IntPtr m_StatThresholds = this.m_StatThresholds

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.StatThresholdsInternal, Epic.OnlineServices.Achievements.StatThresholds>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void set_StatThresholds(Epic.OnlineServices.Achievements.StatThresholds[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.StatThresholdsInternal, Epic.OnlineServices.Achievements.StatThresholds>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void Set(Epic.OnlineServices.Achievements.DefinitionV2 other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean9 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Achievements.StatThresholds[] StatThresholds = other.<StatThresholds>k__BackingField

		    this.StatThresholds = StatThresholds
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.DefinitionV2Internal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean9 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


