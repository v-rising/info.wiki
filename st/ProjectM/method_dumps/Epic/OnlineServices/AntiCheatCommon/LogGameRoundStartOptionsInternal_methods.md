Type: LogGameRoundStartOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal
	System.Void set_SessionIdentifier(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal
	System.Void set_LevelName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal
	System.Void set_ModeName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal
	System.Void set_RoundTimeSeconds(System.UInt32 value)
		this.m_RoundTimeSeconds = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 RoundTimeSeconds = other.<RoundTimeSeconds>k__BackingField
		    this.m_RoundTimeSeconds = RoundTimeSeconds
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


