Type: LeaderboardUserScoreInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal
	Epic.OnlineServices.ProductUserId get_UserId()
		System.IntPtr m_UserId = this.m_UserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal
	System.Int32 get_Score()
		System.Int32 m_Score = this.m_Score
		return m_Score



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal
	System.Void set_Score(System.Int32 value)
		this.m_Score = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal
	System.Void Set(Epic.OnlineServices.Leaderboards.LeaderboardUserScore other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32 Score = other.<Score>k__BackingField
		    this.m_Score = Score
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other != 0)
            goto INSN_1849E1955
        endif

		INSN_1849E1955:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


