Type: SessionSearchSetParameterOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptionsInternal
	System.Void set_Parameter(Epic.OnlineServices.Sessions.AttributeData value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.AttributeDataInternal, Epic.OnlineServices.Sessions.AttributeData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptionsInternal
	System.Void set_ComparisonOp(Epic.OnlineServices.ComparisonOp value)
		this.m_ComparisonOp = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptionsInternal
	System.Void Set(Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions other)

		if (other != 0)
		    Epic.OnlineServices.Sessions.AttributeData Parameter = other.<Parameter>k__BackingField

		    this.Parameter = Parameter
		    Epic.OnlineServices.ComparisonOp ComparisonOp = other.<ComparisonOp>k__BackingField
		    this.m_ComparisonOp = ComparisonOp
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Parameter()
		          = other.
		        this.m_ComparisonOp = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearchSetParameterOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


