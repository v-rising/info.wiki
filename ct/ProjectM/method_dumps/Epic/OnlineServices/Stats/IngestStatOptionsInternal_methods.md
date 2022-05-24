Type: IngestStatOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestStatOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestStatOptionsInternal
	System.Void set_Stats(Epic.OnlineServices.Stats.IngestData[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Stats.IngestDataInternal, Epic.OnlineServices.Stats.IngestData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestStatOptionsInternal
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestStatOptionsInternal
	System.Void Set(Epic.OnlineServices.Stats.IngestStatOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Stats.IngestData[] Stats = other.<Stats>k__BackingField

		    this.Stats = Stats

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestStatOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestStatOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


