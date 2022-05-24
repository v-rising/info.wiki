Type: QueryDefinitionsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptionsInternal
	System.Void set_EpicUserId_DEPRECATED(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptionsInternal
	System.Void set_HiddenAchievementIds_DEPRECATED(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptionsInternal
	System.Void Set(Epic.OnlineServices.Achievements.QueryDefinitionsOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.String[] HiddenAchievementIds_DEPRECATED = other.<HiddenAchievementIds_DEPRECATED>k__BackingField

		    this.HiddenAchievementIds_DEPRECATED = HiddenAchievementIds_DEPRECATED
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


