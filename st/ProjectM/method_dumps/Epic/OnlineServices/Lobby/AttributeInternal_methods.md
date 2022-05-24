Type: AttributeInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeInternal
	Epic.OnlineServices.Lobby.AttributeData get_Data()
		System.IntPtr m_Data = this.m_Data

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeDataInternal, Epic.OnlineServices.Lobby.AttributeData>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeInternal
	System.Void set_Data(Epic.OnlineServices.Lobby.AttributeData value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AttributeDataInternal, Epic.OnlineServices.Lobby.AttributeData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeInternal
	Epic.OnlineServices.Lobby.LobbyAttributeVisibility get_Visibility()
		Epic.OnlineServices.Lobby.LobbyAttributeVisibility m_Visibility = this.m_Visibility
		return m_Visibility



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeInternal
	System.Void set_Visibility(Epic.OnlineServices.Lobby.LobbyAttributeVisibility value)
		this.m_Visibility = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeInternal
	System.Void Set(Epic.OnlineServices.Lobby.Attribute other)

		if (other != 0)
		    Epic.OnlineServices.Lobby.AttributeData Data = other.<Data>k__BackingField

		    this.Data = Data
		    Epic.OnlineServices.Lobby.LobbyAttributeVisibility Visibility = other.<Visibility>k__BackingField
		    this.m_Visibility = Visibility
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Data()
		          = other.
		        this.m_Visibility = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


