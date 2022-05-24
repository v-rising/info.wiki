Type: PageQuery


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQuery
	System.Int32 get_StartIndex()
		System.Int32 StartIndex = this.<StartIndex>k__BackingField
		return StartIndex



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQuery
	System.Void set_StartIndex(System.Int32 value)
		this.<StartIndex>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQuery
	System.Int32 get_MaxCount()
		System.Int32 MaxCount = this.<MaxCount>k__BackingField
		return MaxCount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQuery
	System.Void set_MaxCount(System.Int32 value)
		this.<MaxCount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQuery
	System.Void Set(System.Nullable`1<Epic.OnlineServices.PageQueryInternal> other)

		if ( != 0)

		    T value = .Value
		    this.<StartIndex>k__BackingField = 0

		    T value2 = .Value
		      = .
		    this.<MaxCount>k__BackingField = value2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQuery
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182AC2E80
            endif
		endif
        

		T value = .Value
		this.<StartIndex>k__BackingField = value

		T value2 = .Value
		  = .
		this.<MaxCount>k__BackingField = value2
		return

		INSN_182AC2E80:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PageQuery
	System.Void .ctor()

		base..ctor()
		return


