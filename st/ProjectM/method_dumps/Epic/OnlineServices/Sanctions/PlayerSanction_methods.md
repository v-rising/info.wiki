Type: PlayerSanction


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Int64 get_TimePlaced()
		System.Int64 TimePlaced = this.<TimePlaced>k__BackingField
		return TimePlaced



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Void set_TimePlaced(System.Int64 value)
		this.<TimePlaced>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.String get_Action()
		System.String Action = this.<Action>k__BackingField
		return Action



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Void set_Action(System.String value)
		this.<Action>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Int64 get_TimeExpires()
		System.Int64 TimeExpires = this.<TimeExpires>k__BackingField
		return TimeExpires



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Void set_TimeExpires(System.Int64 value)
		this.<TimeExpires>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.String get_ReferenceId()
		System.String ReferenceId = this.<ReferenceId>k__BackingField
		return ReferenceId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Void set_ReferenceId(System.String value)
		this.<ReferenceId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sanctions.PlayerSanctionInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Action>k__BackingField = local4

		    T value3 = .Value
		      = .

		    T value4 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ReferenceId>k__BackingField = local9
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18481754C
            endif
		endif
        

		T value = .Value

		T value2 = .Value
		  = .
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Action>k__BackingField = PlayerSanctionInternal

		T value3 = .Value
		  = .

		T value4 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ReferenceId>k__BackingField = PlayerSanctionInternal
		return

		INSN_18481754C:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanction
	System.Void .ctor()

		base..ctor()
		return


