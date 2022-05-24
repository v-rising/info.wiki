Type: OnAchievementsUnlockedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_UserId()
		System.IntPtr m_UserId = this.m_UserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfoInternal
	System.String[] get_AchievementIds()
		System.IntPtr m_AchievementIds = this.m_AchievementIds

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.String>()
		return local3


