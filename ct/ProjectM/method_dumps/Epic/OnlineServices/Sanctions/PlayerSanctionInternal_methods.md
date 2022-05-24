Type: PlayerSanctionInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Int64 get_TimePlaced()
		System.Int64 m_TimePlaced = this.m_TimePlaced
		return m_TimePlaced



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Void set_TimePlaced(System.Int64 value)
		this.m_TimePlaced = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.String get_Action()
		System.IntPtr m_Action = this.m_Action

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Void set_Action(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Int64 get_TimeExpires()
		System.Int64 m_TimeExpires = this.m_TimeExpires
		return m_TimeExpires



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Void set_TimeExpires(System.Int64 value)
		this.m_TimeExpires = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.String get_ReferenceId()
		System.IntPtr m_ReferenceId = this.m_ReferenceId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Void set_ReferenceId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Void Set(Epic.OnlineServices.Sanctions.PlayerSanction other)

		if (other != 0)
		    System.Int64 TimePlaced = other.<TimePlaced>k__BackingField
		    this.m_TimePlaced = TimePlaced

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int64 TimeExpires = other.<TimeExpires>k__BackingField
		    this.m_TimeExpires = TimeExpires

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


