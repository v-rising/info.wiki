Type: IngestData


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestData
	System.String get_StatName()
		System.String StatName = this.<StatName>k__BackingField
		return StatName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestData
	System.Void set_StatName(System.String value)
		this.<StatName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestData
	System.Int32 get_IngestAmount()
		System.Int32 IngestAmount = this.<IngestAmount>k__BackingField
		return IngestAmount



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestData
	System.Void set_IngestAmount(System.Int32 value)
		this.<IngestAmount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestData
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Stats.IngestDataInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<StatName>k__BackingField = local4

		    T value2 = .Value
		    this.<IngestAmount>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestData
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184AD1AE0
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<StatName>k__BackingField = IngestDataInternal

		T value2 = .Value
		this.<IngestAmount>k__BackingField = value2
		return

		INSN_184AD1AE0:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.IngestData
	System.Void .ctor()

		base..ctor()
		return


