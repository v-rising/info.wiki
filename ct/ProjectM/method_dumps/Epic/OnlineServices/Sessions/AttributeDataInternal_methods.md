Type: AttributeDataInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataInternal
	System.String get_Key()
		System.IntPtr m_Key = this.m_Key

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataInternal
	System.Void set_Key(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataInternal
	Epic.OnlineServices.Sessions.AttributeDataValue get_Value()
		Epic.OnlineServices.Sessions.AttributeDataValueInternal m_Value = this.m_Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.AttributeDataValueInternal, Epic.OnlineServices.Sessions.AttributeDataValue>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataInternal
	System.Void set_Value(Epic.OnlineServices.Sessions.AttributeDataValue value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.AttributeDataValueInternal>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataInternal
	System.Void Set(Epic.OnlineServices.Sessions.AttributeData other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Sessions.AttributeDataValue Value = other.<Value>k__BackingField

		    this.Value = Value
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose<Epic.OnlineServices.Sessions.AttributeDataValueInternal>()
		return


