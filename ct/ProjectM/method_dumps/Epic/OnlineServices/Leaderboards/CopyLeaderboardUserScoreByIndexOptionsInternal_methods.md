Type: CopyLeaderboardUserScoreByIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptionsInternal
	System.Void set_LeaderboardUserScoreIndex(System.UInt32 value)
		this.m_LeaderboardUserScoreIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptionsInternal
	System.Void set_StatName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptions other)

		if (other != 0)
		    System.UInt32 LeaderboardUserScoreIndex = other.<LeaderboardUserScoreIndex>k__BackingField
		    this.m_LeaderboardUserScoreIndex = LeaderboardUserScoreIndex

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


