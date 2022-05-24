Type: LobbySearchSetParameterOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptionsInternal
	System.Void set_Parameter(Epic.OnlineServices.Lobby.AttributeData value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AttributeDataInternal, Epic.OnlineServices.Lobby.AttributeData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptionsInternal
	System.Void set_ComparisonOp(Epic.OnlineServices.ComparisonOp value)
		this.m_ComparisonOp = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptionsInternal
	System.Void Set(Epic.OnlineServices.Lobby.LobbySearchSetParameterOptions other)

		if (other != 0)
		    Epic.OnlineServices.Lobby.AttributeData Parameter = other.<Parameter>k__BackingField

		    this.Parameter = Parameter
		    Epic.OnlineServices.ComparisonOp ComparisonOp = other.<ComparisonOp>k__BackingField
		    this.m_ComparisonOp = ComparisonOp
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptionsInternal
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

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearchSetParameterOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


