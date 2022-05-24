Type: LobbyModificationAddMemberAttributeOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptionsInternal
	System.Void set_Attribute(Epic.OnlineServices.Lobby.AttributeData value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AttributeDataInternal, Epic.OnlineServices.Lobby.AttributeData>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptionsInternal
	System.Void set_Visibility(Epic.OnlineServices.Lobby.LobbyAttributeVisibility value)
		this.m_Visibility = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptionsInternal
	System.Void Set(Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptions other)

		if (other != 0)
		    Epic.OnlineServices.Lobby.AttributeData Attribute = other.<Attribute>k__BackingField

		    this.Attribute = Attribute
		    Epic.OnlineServices.Lobby.LobbyAttributeVisibility Visibility = other.<Visibility>k__BackingField
		    this.m_Visibility = Visibility
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Attribute()
		          = other.
		        this.m_Visibility = local2
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


