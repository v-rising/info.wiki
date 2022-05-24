Type: QueryLeaderboardUserScoresOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal
	System.Void set_UserIds(Epic.OnlineServices.ProductUserId[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProductUserId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal
	System.Void set_StatInfo(Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal, Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal
	System.Void set_StartTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal
	System.Void set_EndTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal
	System.Void Set(Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptions other)

		if (other != 0)
		    Epic.OnlineServices.ProductUserId[] UserIds = other.<UserIds>k__BackingField

		    this.UserIds = UserIds
		    Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo[] StatInfo = other.<StatInfo>k__BackingField

		    this.StatInfo = StatInfo
		    System.Nullable`1<System.DateTimeOffset> StartTime = other.<StartTime>k__BackingField

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.DateTimeOffset> EndTime = other.<EndTime>k__BackingField

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


