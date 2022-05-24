Type: UserScoresQueryStatInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
	System.String get_StatName()
		System.String StatName = this.<StatName>k__BackingField
		return StatName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
	System.Void set_StatName(System.String value)
		this.<StatName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
	Epic.OnlineServices.Leaderboards.LeaderboardAggregation get_Aggregation()
		Epic.OnlineServices.Leaderboards.LeaderboardAggregation Aggregation = this.<Aggregation>k__BackingField
		return Aggregation



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
	System.Void set_Aggregation(Epic.OnlineServices.Leaderboards.LeaderboardAggregation value)
		this.<Aggregation>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<StatName>k__BackingField = local4

		    T value2 = .Value
		    this.<Aggregation>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A8A6D0
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<StatName>k__BackingField = UserScoresQueryStatInfoInternal

		T value2 = .Value
		this.<Aggregation>k__BackingField = value2
		return

		INSN_184A8A6D0:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.UserScoresQueryStatInfo
	System.Void .ctor()

		base..ctor()
		return


