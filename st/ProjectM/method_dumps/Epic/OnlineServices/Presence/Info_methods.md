Type: Info


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	Epic.OnlineServices.Presence.Status get_Status()
		Epic.OnlineServices.Presence.Status Status = this.<Status>k__BackingField
		return Status



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void set_Status(Epic.OnlineServices.Presence.Status value)
		this.<Status>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	Epic.OnlineServices.EpicAccountId get_UserId()
		Epic.OnlineServices.EpicAccountId UserId = this.<UserId>k__BackingField
		return UserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void set_UserId(Epic.OnlineServices.EpicAccountId value)
		this.<UserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.String get_ProductId()
		System.String ProductId = this.<ProductId>k__BackingField
		return ProductId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void set_ProductId(System.String value)
		this.<ProductId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.String get_ProductVersion()
		System.String ProductVersion = this.<ProductVersion>k__BackingField
		return ProductVersion



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void set_ProductVersion(System.String value)
		this.<ProductVersion>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.String get_Platform()
		System.String Platform = this.<Platform>k__BackingField
		return Platform



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void set_Platform(System.String value)
		this.<Platform>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.String get_RichText()
		System.String RichText = this.<RichText>k__BackingField
		return RichText



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void set_RichText(System.String value)
		this.<RichText>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	Epic.OnlineServices.Presence.DataRecord[] get_Records()
		Epic.OnlineServices.Presence.DataRecord[] Records = this.<Records>k__BackingField
		return Records



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void set_Records(Epic.OnlineServices.Presence.DataRecord[] value)
		this.<Records>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.String get_ProductName()
		System.String ProductName = this.<ProductName>k__BackingField
		return ProductName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void set_ProductName(System.String value)
		this.<ProductName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Presence.InfoInternal> other)

		if ( != 0)

		    T value = .Value
		    this.<Status>k__BackingField = constant8

		    T value2 = .Value
		      = .
		      = .
		      = .
		    ulong local4 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<UserId>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ProductId>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ProductVersion>k__BackingField = other

		    T value5 = .Value
		      = .
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Platform>k__BackingField = other

		    T value6 = .Value
		      = .
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<RichText>k__BackingField = other

		    T value7 = .Value
		      = .

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Presence.DataRecordInternal, Epic.OnlineServices.Presence.DataRecord>()
		    this.<Records>k__BackingField = other

		    T value8 = .Value

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ProductName>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184AD15C9
            endif
		endif
        

		this.Set()
		return

		INSN_184AD15C9:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.Info
	System.Void .ctor()

		base..ctor()
		return


