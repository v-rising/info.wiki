Type: StatThresholdsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholdsInternal
	System.String get_Name()
		System.IntPtr m_Name = this.m_Name

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholdsInternal
	System.Void set_Name(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholdsInternal
	System.Int32 get_Threshold()
		System.Int32 m_Threshold = this.m_Threshold
		return m_Threshold



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholdsInternal
	System.Void set_Threshold(System.Int32 value)
		this.m_Threshold = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholdsInternal
	System.Void Set(Epic.OnlineServices.Achievements.StatThresholds other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32 Threshold = other.<Threshold>k__BackingField
		    this.m_Threshold = Threshold
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholdsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.StatThresholdsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


