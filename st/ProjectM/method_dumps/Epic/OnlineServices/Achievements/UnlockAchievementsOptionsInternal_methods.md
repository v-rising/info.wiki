Type: UnlockAchievementsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptionsInternal
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptionsInternal
	System.Void set_AchievementIds(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptionsInternal
	System.Void Set(Epic.OnlineServices.Achievements.UnlockAchievementsOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.String[] AchievementIds = other.<AchievementIds>k__BackingField

		    this.AchievementIds = AchievementIds
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


