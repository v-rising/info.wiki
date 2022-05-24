Type: CopyStatByIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.CopyStatByIndexOptionsInternal
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.CopyStatByIndexOptionsInternal
	System.Void set_StatIndex(System.UInt32 value)
		this.m_StatIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.CopyStatByIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.Stats.CopyStatByIndexOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 StatIndex = other.<StatIndex>k__BackingField
		    this.m_StatIndex = StatIndex
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.CopyStatByIndexOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.CopyStatByIndexOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


