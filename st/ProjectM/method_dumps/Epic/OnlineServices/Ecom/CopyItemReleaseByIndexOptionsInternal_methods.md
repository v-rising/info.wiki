Type: CopyItemReleaseByIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptionsInternal
	System.Void set_ItemId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptionsInternal
	System.Void set_ReleaseIndex(System.UInt32 value)
		this.m_ReleaseIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 ReleaseIndex = other.<ReleaseIndex>k__BackingField
		    this.m_ReleaseIndex = ReleaseIndex
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


