Type: OnUnlockAchievementsCompleteCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_UserId()
		System.IntPtr m_UserId = this.m_UserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfoInternal
	System.UInt32 get_AchievementsCount()
		System.UInt32 m_AchievementsCount = this.m_AchievementsCount
		return m_AchievementsCount


