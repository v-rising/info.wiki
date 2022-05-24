Type: LeaderboardRecordInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	Epic.OnlineServices.ProductUserId get_UserId()
		System.IntPtr m_UserId = this.m_UserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.UInt32 get_Rank()
		System.UInt32 m_Rank = this.m_Rank
		return m_Rank



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.Void set_Rank(System.UInt32 value)
		this.m_Rank = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.Int32 get_Score()
		System.Int32 m_Score = this.m_Score
		return m_Score



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.Void set_Score(System.Int32 value)
		this.m_Score = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.String get_UserDisplayName()
		System.IntPtr m_UserDisplayName = this.m_UserDisplayName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.Void set_UserDisplayName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.Void Set(Epic.OnlineServices.Leaderboards.LeaderboardRecord other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 Rank = other.<Rank>k__BackingField
		    this.m_Rank = Rank
		    System.Int32 Score = other.<Score>k__BackingField
		    this.m_Score = Score

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


