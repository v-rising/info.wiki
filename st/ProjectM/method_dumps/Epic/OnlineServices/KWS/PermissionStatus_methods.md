Type: PermissionStatus


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatus
	System.String get_Name()
		System.String Name = this.<Name>k__BackingField
		return Name



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatus
	System.Void set_Name(System.String value)
		this.<Name>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatus
	Epic.OnlineServices.KWS.KWSPermissionStatus get_Status()
		Epic.OnlineServices.KWS.KWSPermissionStatus Status = this.<Status>k__BackingField
		return Status



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatus
	System.Void set_Status(Epic.OnlineServices.KWS.KWSPermissionStatus value)
		this.<Status>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatus
	System.Void Set(System.Nullable`1<Epic.OnlineServices.KWS.PermissionStatusInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Name>k__BackingField = local4

		    T value2 = .Value
		    this.<Status>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatus
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184B6F720
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Name>k__BackingField = PermissionStatusInternal

		T value2 = .Value
		this.<Status>k__BackingField = value2
		return

		INSN_184B6F720:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.PermissionStatus
	System.Void .ctor()

		base..ctor()
		return


