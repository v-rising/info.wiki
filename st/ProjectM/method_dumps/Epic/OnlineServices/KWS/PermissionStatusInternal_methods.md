Type: PermissionStatusInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatusInternal
	System.String get_Name()
		System.IntPtr m_Name = this.m_Name

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatusInternal
	System.Void set_Name(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatusInternal
	Epic.OnlineServices.KWS.KWSPermissionStatus get_Status()
		Epic.OnlineServices.KWS.KWSPermissionStatus m_Status = this.m_Status
		return m_Status



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatusInternal
	System.Void set_Status(Epic.OnlineServices.KWS.KWSPermissionStatus value)
		this.m_Status = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatusInternal
	System.Void Set(Epic.OnlineServices.KWS.PermissionStatus other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.KWS.KWSPermissionStatus Status = other.<Status>k__BackingField
		    this.m_Status = Status
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatusInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatusInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


