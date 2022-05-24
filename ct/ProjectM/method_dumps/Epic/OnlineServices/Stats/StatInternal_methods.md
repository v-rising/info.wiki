Type: StatInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.String get_Name()
		System.IntPtr m_Name = this.m_Name

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Void set_Name(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Nullable`1<System.DateTimeOffset> get_StartTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ApiVersion = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Void set_StartTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Nullable`1<System.DateTimeOffset> get_EndTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ApiVersion = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Void set_EndTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Int32 get_Value()
		System.Int32 m_Value = this.m_Value
		return m_Value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Void set_Value(System.Int32 value)
		this.m_Value = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Void Set(Epic.OnlineServices.Stats.Stat other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.DateTimeOffset> StartTime = other.<StartTime>k__BackingField

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.DateTimeOffset> EndTime = other.<EndTime>k__BackingField

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32 Value = other.<Value>k__BackingField
		    this.m_Value = Value
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


