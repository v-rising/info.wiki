Type: LeaderboardUserScore


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
	Epic.OnlineServices.ProductUserId get_UserId()
		Epic.OnlineServices.ProductUserId UserId = this.<UserId>k__BackingField
		return UserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)
		this.<UserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
	System.Int32 get_Score()
		System.Int32 Score = this.<Score>k__BackingField
		return Score



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
	System.Void set_Score(System.Int32 value)
		this.<Score>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<UserId>k__BackingField = local4

		    T value2 = .Value
		    this.<Score>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1849E1CE0
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<UserId>k__BackingField = LeaderboardUserScoreInternal

		T value2 = .Value
		this.<Score>k__BackingField = value2
		return

		INSN_1849E1CE0:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardUserScore
	System.Void .ctor()

		base..ctor()
		return


