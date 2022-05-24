Type: VerifyIdTokenCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_ApplicationId()
		System.String ApplicationId = this.<ApplicationId>k__BackingField
		return ApplicationId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_ApplicationId(System.String value)
		this.<ApplicationId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_ClientId()
		System.String ClientId = this.<ClientId>k__BackingField
		return ClientId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_ClientId(System.String value)
		this.<ClientId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_ProductId()
		System.String ProductId = this.<ProductId>k__BackingField
		return ProductId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_ProductId(System.String value)
		this.<ProductId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_SandboxId()
		System.String SandboxId = this.<SandboxId>k__BackingField
		return SandboxId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_SandboxId(System.String value)
		this.<SandboxId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_DeploymentId()
		System.String DeploymentId = this.<DeploymentId>k__BackingField
		return DeploymentId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_DeploymentId(System.String value)
		this.<DeploymentId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_DisplayName()
		System.String DisplayName = this.<DisplayName>k__BackingField
		return DisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_DisplayName(System.String value)
		this.<DisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Boolean get_IsExternalAccountInfoPresent()
		System.Boolean IsExternalAccountInfoPresent = this.<IsExternalAccountInfoPresent>k__BackingField
		return IsExternalAccountInfoPresent



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_IsExternalAccountInfoPresent(System.Boolean value)
		this.<IsExternalAccountInfoPresent>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	Epic.OnlineServices.ExternalAccountType get_ExternalAccountIdType()
		Epic.OnlineServices.ExternalAccountType ExternalAccountIdType = this.<ExternalAccountIdType>k__BackingField
		return ExternalAccountIdType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_ExternalAccountIdType(Epic.OnlineServices.ExternalAccountType value)
		this.<ExternalAccountIdType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_ExternalAccountId()
		System.String ExternalAccountId = this.<ExternalAccountId>k__BackingField
		return ExternalAccountId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_ExternalAccountId(System.String value)
		this.<ExternalAccountId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_ExternalAccountDisplayName()
		System.String ExternalAccountDisplayName = this.<ExternalAccountDisplayName>k__BackingField
		return ExternalAccountDisplayName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_ExternalAccountDisplayName(System.String value)
		this.<ExternalAccountDisplayName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.String get_Platform()
		System.String Platform = this.<Platform>k__BackingField
		return Platform



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void set_Platform(System.String value)
		this.<Platform>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .
		      = .
		      = .
		      = .
		      = .
		    ulong local4 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ApplicationId>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientId>k__BackingField = other

		    T value5 = .Value
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ProductId>k__BackingField = other

		    T value6 = .Value
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<SandboxId>k__BackingField = other

		    T value7 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DeploymentId>k__BackingField = other

		    T value8 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DisplayName>k__BackingField = other

		    T value9 = .Value
		      = .
		      = .

		    System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsExternalAccountInfoPresent>k__BackingField = boolean8

		    T value10 = .Value
		      = .

		    T value11 = .Value
		      = .
		      = .

		    System.Boolean boolean9 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ExternalAccountId>k__BackingField = other

		    T value12 = .Value
		      = .

		    System.Boolean boolean10 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ExternalAccountDisplayName>k__BackingField = other

		    T value13 = .Value
		      = .

		    System.Boolean boolean11 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Platform>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A90D76
            endif
		endif
        

		this.Set()
		return

		INSN_184A90D76:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


