Type: AttributeData


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeData
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeData
	System.Void set_Key(System.String value)
		this.<Key>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeData
	Epic.OnlineServices.Sessions.AttributeDataValue get_Value()
		Epic.OnlineServices.Sessions.AttributeDataValue Value = this.<Value>k__BackingField
		return Value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeData
	System.Void set_Value(Epic.OnlineServices.Sessions.AttributeDataValue value)
		this.<Value>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeData
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.AttributeDataInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Key>k__BackingField = local4

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.AttributeDataValueInternal, Epic.OnlineServices.Sessions.AttributeDataValue>()
		    this.<Value>k__BackingField = local10
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeData
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1822D81D2
            endif
		endif
        

		T value = .Value
		  = .
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Key>k__BackingField = AttributeDataInternal

		T value2 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.AttributeDataValueInternal, Epic.OnlineServices.Sessions.AttributeDataValue>()
		this.<Value>k__BackingField = AttributeDataInternal
		return

		INSN_1822D81D2:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeData
	System.Void .ctor()

		base..ctor()
		return


