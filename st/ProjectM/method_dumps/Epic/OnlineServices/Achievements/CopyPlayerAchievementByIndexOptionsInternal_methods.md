Type: CopyPlayerAchievementByIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptionsInternal
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptionsInternal
	System.Void set_AchievementIndex(System.UInt32 value)
		this.m_AchievementIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 AchievementIndex = other.<AchievementIndex>k__BackingField
		    this.m_AchievementIndex = AchievementIndex

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptionsInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other != 0)
            goto INSN_184A240E5
        endif

		INSN_184A240E5:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


