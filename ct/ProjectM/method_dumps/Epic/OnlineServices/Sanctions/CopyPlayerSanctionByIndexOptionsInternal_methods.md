Type: CopyPlayerSanctionByIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptionsInternal
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptionsInternal
	System.Void set_SanctionIndex(System.UInt32 value)
		this.m_SanctionIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 SanctionIndex = other.<SanctionIndex>k__BackingField
		    this.m_SanctionIndex = SanctionIndex
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


