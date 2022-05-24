Type: UserScoresQueryStatInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal
	System.String get_StatName()
		System.IntPtr m_StatName = this.m_StatName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal
	System.Void set_StatName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal
	Epic.OnlineServices.Leaderboards.LeaderboardAggregation get_Aggregation()
		Epic.OnlineServices.Leaderboards.LeaderboardAggregation m_Aggregation = this.m_Aggregation
		return m_Aggregation



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal
	System.Void set_Aggregation(Epic.OnlineServices.Leaderboards.LeaderboardAggregation value)
		this.m_Aggregation = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal
	System.Void Set(Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Leaderboards.LeaderboardAggregation Aggregation = other.<Aggregation>k__BackingField
		    this.m_Aggregation = Aggregation
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


