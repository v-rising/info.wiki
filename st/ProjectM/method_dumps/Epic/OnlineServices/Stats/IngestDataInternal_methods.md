Type: IngestDataInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestDataInternal
	System.String get_StatName()
		System.IntPtr m_StatName = this.m_StatName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestDataInternal
	System.Void set_StatName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestDataInternal
	System.Int32 get_IngestAmount()
		System.Int32 m_IngestAmount = this.m_IngestAmount
		return m_IngestAmount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestDataInternal
	System.Void set_IngestAmount(System.Int32 value)
		this.m_IngestAmount = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestDataInternal
	System.Void Set(Epic.OnlineServices.Stats.IngestData other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32 IngestAmount = other.<IngestAmount>k__BackingField
		    this.m_IngestAmount = IngestAmount
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestDataInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestDataInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


