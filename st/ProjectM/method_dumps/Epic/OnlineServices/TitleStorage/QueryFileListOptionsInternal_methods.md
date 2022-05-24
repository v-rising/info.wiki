Type: QueryFileListOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.QueryFileListOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.QueryFileListOptionsInternal
	System.Void set_ListOfTags(System.String[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.QueryFileListOptionsInternal
	System.Void Set(Epic.OnlineServices.TitleStorage.QueryFileListOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.String[] ListOfTags = other.<ListOfTags>k__BackingField

		    this.ListOfTags = ListOfTags
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.QueryFileListOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.QueryFileListOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


