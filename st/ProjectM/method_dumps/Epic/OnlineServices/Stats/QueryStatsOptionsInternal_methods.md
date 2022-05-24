Type: QueryStatsOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal
	System.Void set_StartTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal
	System.Void set_EndTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal
	System.Void set_StatNames(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal
	System.Void Set(Epic.OnlineServices.Stats.QueryStatsOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.DateTimeOffset> StartTime = other.<StartTime>k__BackingField

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.DateTimeOffset> EndTime = other.<EndTime>k__BackingField

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.String[] StatNames = other.<StatNames>k__BackingField

		    this.StatNames = StatNames

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.QueryStatsOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


