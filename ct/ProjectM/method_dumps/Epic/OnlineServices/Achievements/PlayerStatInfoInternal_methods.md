Type: PlayerStatInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.String get_Name()
		System.IntPtr m_Name = this.m_Name

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.Void set_Name(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.Int32 get_CurrentValue()
		System.Int32 m_CurrentValue = this.m_CurrentValue
		return m_CurrentValue



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.Void set_CurrentValue(System.Int32 value)
		this.m_CurrentValue = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.Int32 get_ThresholdValue()
		System.Int32 m_ThresholdValue = this.m_ThresholdValue
		return m_ThresholdValue



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.Void set_ThresholdValue(System.Int32 value)
		this.m_ThresholdValue = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.Void Set(Epic.OnlineServices.Achievements.PlayerStatInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32 CurrentValue = other.<CurrentValue>k__BackingField
		    this.m_CurrentValue = CurrentValue
		    System.Int32 ThresholdValue = other.<ThresholdValue>k__BackingField
		    this.m_ThresholdValue = ThresholdValue
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


