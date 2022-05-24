Type: Definition


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.String get_LeaderboardId()
		System.String LeaderboardId = this.<LeaderboardId>k__BackingField
		return LeaderboardId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Void set_LeaderboardId(System.String value)
		this.<LeaderboardId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.String get_StatName()
		System.String StatName = this.<StatName>k__BackingField
		return StatName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Void set_StatName(System.String value)
		this.<StatName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	Epic.OnlineServices.Leaderboards.LeaderboardAggregation get_Aggregation()
		Epic.OnlineServices.Leaderboards.LeaderboardAggregation Aggregation = this.<Aggregation>k__BackingField
		return Aggregation



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Void set_Aggregation(Epic.OnlineServices.Leaderboards.LeaderboardAggregation value)
		this.<Aggregation>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Nullable`1<System.DateTimeOffset> get_StartTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Void set_StartTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<StartTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Nullable`1<System.DateTimeOffset> get_EndTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Void set_EndTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<EndTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Leaderboards.DefinitionInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LeaderboardId>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<StatName>k__BackingField = other

		    T value3 = .Value
		      = .

		    T value4 = .Value
		      = .
		    ulong local10 = 0

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<StartTime>k__BackingField = constant9

		    T value5 = .Value
		      = .
		    ulong local14 = 0

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<EndTime>k__BackingField = constant9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1849C52C3
            endif
		endif
        

		this.Set()
		return

		INSN_1849C52C3:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.Definition
	System.Void .ctor()

		base..ctor()
		return


