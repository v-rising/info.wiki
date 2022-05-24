Type: DataRecord


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.DataRecord
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.DataRecord
	System.Void set_Key(System.String value)
		this.<Key>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.DataRecord
	System.String get_Value()
		System.String Value = this.<Value>k__BackingField
		return Value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.DataRecord
	System.Void set_Value(System.String value)
		this.<Value>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.DataRecord
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Presence.DataRecordInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Key>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Value>k__BackingField = local8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.DataRecord
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184B864F2
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Key>k__BackingField = DataRecordInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Value>k__BackingField = DataRecordInternal
		return

		INSN_184B864F2:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.DataRecord
	System.Void .ctor()

		base..ctor()
		return


