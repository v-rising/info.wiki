Type: PlayerStatInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.String get_Name()
		System.String Name = this.<Name>k__BackingField
		return Name



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.Void set_Name(System.String value)
		this.<Name>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.Int32 get_CurrentValue()
		System.Int32 CurrentValue = this.<CurrentValue>k__BackingField
		return CurrentValue



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.Void set_CurrentValue(System.Int32 value)
		this.<CurrentValue>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.Int32 get_ThresholdValue()
		System.Int32 ThresholdValue = this.<ThresholdValue>k__BackingField
		return ThresholdValue



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.Void set_ThresholdValue(System.Int32 value)
		this.<ThresholdValue>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Achievements.PlayerStatInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Name>k__BackingField = local4

		    T value2 = .Value
		    this.<CurrentValue>k__BackingField = 0

		    T value3 = .Value
		    this.<ThresholdValue>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18203D9BA
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Name>k__BackingField = PlayerStatInfoInternal

		T value2 = .Value
		this.<CurrentValue>k__BackingField = value2

		T value3 = .Value
		this.<ThresholdValue>k__BackingField = value3
		return

		INSN_18203D9BA:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfo
	System.Void .ctor()

		base..ctor()
		return


