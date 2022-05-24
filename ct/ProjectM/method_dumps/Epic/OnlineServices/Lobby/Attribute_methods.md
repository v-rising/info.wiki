Type: Attribute


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.Attribute
	Epic.OnlineServices.Lobby.AttributeData get_Data()
		Epic.OnlineServices.Lobby.AttributeData Data = this.<Data>k__BackingField
		return Data



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.Attribute
	System.Void set_Data(Epic.OnlineServices.Lobby.AttributeData value)
		this.<Data>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.Attribute
	Epic.OnlineServices.Lobby.LobbyAttributeVisibility get_Visibility()
		Epic.OnlineServices.Lobby.LobbyAttributeVisibility Visibility = this.<Visibility>k__BackingField
		return Visibility



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.Attribute
	System.Void set_Visibility(Epic.OnlineServices.Lobby.LobbyAttributeVisibility value)
		this.<Visibility>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.Attribute
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.AttributeInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeDataInternal, Epic.OnlineServices.Lobby.AttributeData>()
		    this.<Data>k__BackingField = local4

		    T value2 = .Value
		    this.<Visibility>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.Attribute
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1822D86D0
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeDataInternal, Epic.OnlineServices.Lobby.AttributeData>()
		this.<Data>k__BackingField = AttributeInternal

		T value2 = .Value
		this.<Visibility>k__BackingField = value2
		return

		INSN_1822D86D0:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.Attribute
	System.Void .ctor()

		base..ctor()
		return


