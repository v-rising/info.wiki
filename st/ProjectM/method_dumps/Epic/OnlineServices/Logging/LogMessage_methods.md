Type: LogMessage


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	System.String get_Category()
		System.String Category = this.<Category>k__BackingField
		return Category



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	System.Void set_Category(System.String value)
		this.<Category>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	System.String get_Message()
		System.String Message = this.<Message>k__BackingField
		return Message



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	System.Void set_Message(System.String value)
		this.<Message>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	Epic.OnlineServices.Logging.LogLevel get_Level()
		Epic.OnlineServices.Logging.LogLevel Level = this.<Level>k__BackingField
		return Level



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	System.Void set_Level(Epic.OnlineServices.Logging.LogLevel value)
		this.<Level>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Logging.LogMessageInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Category>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Message>k__BackingField = local9

		    T value3 = .Value
		    this.<Level>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184C22E6E
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Category>k__BackingField = LogMessageInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Message>k__BackingField = LogMessageInternal

		T value3 = .Value
		this.<Level>k__BackingField = value3
		return

		INSN_184C22E6E:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Logging.LogMessage
	System.Void .ctor()

		base..ctor()
		return


