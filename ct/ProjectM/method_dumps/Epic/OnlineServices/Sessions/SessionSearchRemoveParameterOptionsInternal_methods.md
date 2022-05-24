Type: SessionSearchRemoveParameterOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptionsInternal
	System.Void set_Key(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptionsInternal
	System.Void set_ComparisonOp(Epic.OnlineServices.ComparisonOp value)
		this.m_ComparisonOp = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptionsInternal
	System.Void Set(Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.ComparisonOp ComparisonOp = other.<ComparisonOp>k__BackingField
		    this.m_ComparisonOp = ComparisonOp
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


