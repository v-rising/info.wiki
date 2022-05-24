Type: AttributeData


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeData
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeData
	System.Void set_Key(System.String value)
		this.<Key>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeData
	Epic.OnlineServices.Lobby.AttributeDataValue get_Value()
		Epic.OnlineServices.Lobby.AttributeDataValue Value = this.<Value>k__BackingField
		return Value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeData
	System.Void set_Value(Epic.OnlineServices.Lobby.AttributeDataValue value)
		this.<Value>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeData
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Lobby.AttributeDataInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Key>k__BackingField = local4

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeDataValueInternal, Epic.OnlineServices.Lobby.AttributeDataValue>()
		    this.<Value>k__BackingField = local10
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeData
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18493E492
            endif
		endif
        

		T value = .Value
		  = .
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Key>k__BackingField = AttributeDataInternal

		T value2 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeDataValueInternal, Epic.OnlineServices.Lobby.AttributeDataValue>()
		this.<Value>k__BackingField = AttributeDataInternal
		return

		INSN_18493E492:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.AttributeData
	System.Void .ctor()

		base..ctor()
		return


