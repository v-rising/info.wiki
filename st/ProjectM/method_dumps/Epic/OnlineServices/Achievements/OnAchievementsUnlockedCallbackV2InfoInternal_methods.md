Type: OnAchievementsUnlockedCallbackV2InfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2InfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2InfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2InfoInternal
	Epic.OnlineServices.ProductUserId get_UserId()
		System.IntPtr m_UserId = this.m_UserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2InfoInternal
	System.String get_AchievementId()
		System.IntPtr m_AchievementId = this.m_AchievementId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2InfoInternal
	System.Nullable`1<System.DateTimeOffset> get_UnlockTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ClientData = local1
		return this


