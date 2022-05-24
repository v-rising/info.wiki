Type: Stat


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.String get_Name()
		System.String Name = this.<Name>k__BackingField
		return Name



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Void set_Name(System.String value)
		this.<Name>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Nullable`1<System.DateTimeOffset> get_StartTime()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Void set_StartTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<StartTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Nullable`1<System.DateTimeOffset> get_EndTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Void set_EndTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<EndTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Int32 get_Value()
		System.Int32 Value = this.<Value>k__BackingField
		return Value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Void set_Value(System.Int32 value)
		this.<Value>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Stats.StatInternal> other)
		ulong local2 = 0

		if ( != local2)

		    T value = .Value
		      = .

		    System.String name = .Name
		    this.<Name>k__BackingField = name

		    T value2 = .Value
		      = .

		    System.Nullable`1<System.DateTimeOffset> startTime = .StartTime
		    this.<StartTime>k__BackingField = constant10

		    T value3 = .Value
		      = .

		    System.Nullable`1<System.DateTimeOffset> endTime = .EndTime
		    this.<EndTime>k__BackingField = constant13

		    T value4 = .Value
		      = .
		    this.<Value>k__BackingField = value4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1847F492E
            endif
		endif
        
		ulong local2 = 0

		T value = .Value
		  = .

		System.String name = .Name
		this.<Name>k__BackingField = name

		T value2 = .Value
		  = .

		System.Nullable`1<System.DateTimeOffset> startTime = .StartTime
		this.<StartTime>k__BackingField = constant22

		T value3 = .Value
		  = .

		System.Nullable`1<System.DateTimeOffset> endTime = .EndTime
		this.<EndTime>k__BackingField = constant25

		T value4 = .Value
		  = .
		this.<Value>k__BackingField = value4
		return

		INSN_1847F492E:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.Stat
	System.Void .ctor()

		base..ctor()
		return


