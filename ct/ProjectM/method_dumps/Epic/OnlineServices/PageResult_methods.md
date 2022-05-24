Type: PageResult


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Int32 get_StartIndex()
		System.Int32 StartIndex = this.<StartIndex>k__BackingField
		return StartIndex



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Void set_StartIndex(System.Int32 value)
		this.<StartIndex>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Int32 get_Count()
		System.Int32 Count = this.<Count>k__BackingField
		return Count



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Void set_Count(System.Int32 value)
		this.<Count>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Int32 get_TotalCount()
		System.Int32 TotalCount = this.<TotalCount>k__BackingField
		return TotalCount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Void set_TotalCount(System.Int32 value)
		this.<TotalCount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Void Set(System.Nullable`1<Epic.OnlineServices.PageResultInternal> other)

		if ( != 0)

		    T value = .Value
		    this.<StartIndex>k__BackingField = 0

		    T value2 = .Value
		    this.<Count>k__BackingField = 0

		    T value3 = .Value
		      = .
		    this.<TotalCount>k__BackingField = value3
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Void Set(System.Object other)

		if (constant2 == 0)
		endif
        

		if (constant6 == 0)
            goto INSN_182AC2FA3
        endif

		if ("{il2cpp array field il2cppMethodInfo->}" != other)
            goto INSN_182AC3064
        endif

		INSN_182AC2FA3:

		T value = .Value
		this.<StartIndex>k__BackingField = value

		T value2 = .Value
		this.<Count>k__BackingField = value2

		T value3 = .Value
		  = .
		this.<TotalCount>k__BackingField = value3
		return

		INSN_182AC3064:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageResult
	System.Void .ctor()

		base..ctor()
		return


