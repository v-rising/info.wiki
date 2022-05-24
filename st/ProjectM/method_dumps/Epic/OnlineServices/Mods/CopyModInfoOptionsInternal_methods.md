Type: CopyModInfoOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.CopyModInfoOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.CopyModInfoOptionsInternal
	System.Void set_Type(Epic.OnlineServices.Mods.ModEnumerationType value)
		this.m_Type = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.CopyModInfoOptionsInternal
	System.Void Set(Epic.OnlineServices.Mods.CopyModInfoOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Mods.ModEnumerationType Type = other.<Type>k__BackingField
		    this.m_Type = Type
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.CopyModInfoOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.CopyModInfoOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


