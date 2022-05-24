Type: DefinitionInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.String get_LeaderboardId()
		System.IntPtr m_LeaderboardId = this.m_LeaderboardId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Void set_LeaderboardId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.String get_StatName()
		System.IntPtr m_StatName = this.m_StatName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Void set_StatName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	Epic.OnlineServices.Leaderboards.LeaderboardAggregation get_Aggregation()
		Epic.OnlineServices.Leaderboards.LeaderboardAggregation m_Aggregation = this.m_Aggregation
		return m_Aggregation



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Void set_Aggregation(Epic.OnlineServices.Leaderboards.LeaderboardAggregation value)
		this.m_Aggregation = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Nullable`1<System.DateTimeOffset> get_StartTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ApiVersion = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Void set_StartTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Nullable`1<System.DateTimeOffset> get_EndTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ApiVersion = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Void set_EndTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Void Set(Epic.OnlineServices.Leaderboards.Definition other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Leaderboards.LeaderboardAggregation Aggregation = other.<Aggregation>k__BackingField
		    this.m_Aggregation = Aggregation
		    System.Nullable`1<System.DateTimeOffset> StartTime = other.<StartTime>k__BackingField

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.DateTimeOffset> EndTime = other.<EndTime>k__BackingField

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.DefinitionInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


