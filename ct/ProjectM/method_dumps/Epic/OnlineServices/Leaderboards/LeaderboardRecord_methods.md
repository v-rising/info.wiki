Type: LeaderboardRecord


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	Epic.OnlineServices.ProductUserId get_UserId()
		Epic.OnlineServices.ProductUserId UserId = this.<UserId>k__BackingField
		return UserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.Void set_UserId(Epic.OnlineServices.ProductUserId value)
		this.<UserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.UInt32 get_Rank()
		System.UInt32 Rank = this.<Rank>k__BackingField
		return Rank



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.Void set_Rank(System.UInt32 value)
		this.<Rank>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.Int32 get_Score()
		System.Int32 Score = this.<Score>k__BackingField
		return Score



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.Void set_Score(System.Int32 value)
		this.<Score>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.String get_UserDisplayName()
		System.String UserDisplayName = this.<UserDisplayName>k__BackingField
		return UserDisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.Void set_UserDisplayName(System.String value)
		this.<UserDisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<UserId>k__BackingField = local4

		    T value2 = .Value
		      = .

		    T value3 = .Value
		      = .
		    this.<Score>k__BackingField = value3

		    T value4 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<UserDisplayName>k__BackingField = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182441D2F
            endif
		endif
        

		T value = .Value
		  = .
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<UserId>k__BackingField = LeaderboardRecordInternal

		T value2 = .Value
		  = .

		T value3 = .Value
		  = .
		this.<Score>k__BackingField = value3

		T value4 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<UserDisplayName>k__BackingField = LeaderboardRecordInternal
		return

		INSN_182441D2F:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardRecord
	System.Void .ctor()

		base..ctor()
		return


