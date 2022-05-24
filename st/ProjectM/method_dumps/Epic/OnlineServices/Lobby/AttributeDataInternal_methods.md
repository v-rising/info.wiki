Type: AttributeDataInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeDataInternal
	System.String get_Key()
		System.IntPtr m_Key = this.m_Key

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeDataInternal
	System.Void set_Key(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeDataInternal
	Epic.OnlineServices.Lobby.AttributeDataValue get_Value()
		Epic.OnlineServices.Lobby.AttributeDataValueInternal m_Value = this.m_Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeDataValueInternal, Epic.OnlineServices.Lobby.AttributeDataValue>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeDataInternal
	System.Void set_Value(Epic.OnlineServices.Lobby.AttributeDataValue value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AttributeDataValueInternal>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeDataInternal
	System.Void Set(Epic.OnlineServices.Lobby.AttributeData other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Lobby.AttributeDataValue Value = other.<Value>k__BackingField

		    this.Value = Value
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeDataInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeDataInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose<Epic.OnlineServices.Lobby.AttributeDataValueInternal>()
		return


