Type: StatThresholds


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholds
	System.String get_Name()
		System.String Name = this.<Name>k__BackingField
		return Name



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholds
	System.Void set_Name(System.String value)
		this.<Name>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholds
	System.Int32 get_Threshold()
		System.Int32 Threshold = this.<Threshold>k__BackingField
		return Threshold



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholds
	System.Void set_Threshold(System.Int32 value)
		this.<Threshold>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholds
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.StatThresholdsInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Name>k__BackingField = local4

		    T value2 = .Value
		    this.<Threshold>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholds
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182C096D0
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Name>k__BackingField = StatThresholdsInternal

		T value2 = .Value
		this.<Threshold>k__BackingField = value2
		return

		INSN_182C096D0:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholds
	System.Void .ctor()

		base..ctor()
		return


