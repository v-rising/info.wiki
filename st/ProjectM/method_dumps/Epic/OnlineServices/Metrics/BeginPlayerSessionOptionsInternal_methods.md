Type: BeginPlayerSessionOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal
	System.Void set_AccountId(Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal
	System.Void set_DisplayName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal
	System.Void set_ControllerType(Epic.OnlineServices.Metrics.UserControllerType value)
		this.m_ControllerType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal
	System.Void set_ServerIp(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal
	System.Void set_GameSessionId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal
	System.Void Set(Epic.OnlineServices.Metrics.BeginPlayerSessionOptions other)

		if (other != 0)
		    Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId AccountId = other.<AccountId>k__BackingField

		    this.AccountId = AccountId

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Metrics.UserControllerType ControllerType = other.<ControllerType>k__BackingField
		    this.m_ControllerType = ControllerType

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose<Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal>()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


