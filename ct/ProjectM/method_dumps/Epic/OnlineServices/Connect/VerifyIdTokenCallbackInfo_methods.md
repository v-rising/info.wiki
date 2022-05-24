Type: VerifyIdTokenCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	Epic.OnlineServices.ProductUserId get_ProductUserId()
		Epic.OnlineServices.ProductUserId ProductUserId = this.<ProductUserId>k__BackingField
		return ProductUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_ProductUserId(Epic.OnlineServices.ProductUserId value)
		this.<ProductUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Boolean get_IsAccountInfoPresent()
		System.Boolean IsAccountInfoPresent = this.<IsAccountInfoPresent>k__BackingField
		return IsAccountInfoPresent



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_IsAccountInfoPresent(System.Boolean value)
		this.<IsAccountInfoPresent>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	Epic.OnlineServices.ExternalAccountType get_AccountIdType()
		Epic.OnlineServices.ExternalAccountType AccountIdType = this.<AccountIdType>k__BackingField
		return AccountIdType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_AccountIdType(Epic.OnlineServices.ExternalAccountType value)
		this.<AccountIdType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.String get_AccountId()
		System.String AccountId = this.<AccountId>k__BackingField
		return AccountId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_AccountId(System.String value)
		this.<AccountId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.String get_Platform()
		System.String Platform = this.<Platform>k__BackingField
		return Platform



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_Platform(System.String value)
		this.<Platform>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.String get_DeviceType()
		System.String DeviceType = this.<DeviceType>k__BackingField
		return DeviceType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_DeviceType(System.String value)
		this.<DeviceType>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.String get_ClientId()
		System.String ClientId = this.<ClientId>k__BackingField
		return ClientId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_ClientId(System.String value)
		this.<ClientId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.String get_ProductId()
		System.String ProductId = this.<ProductId>k__BackingField
		return ProductId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_ProductId(System.String value)
		this.<ProductId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.String get_SandboxId()
		System.String SandboxId = this.<SandboxId>k__BackingField
		return SandboxId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_SandboxId(System.String value)
		this.<SandboxId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.String get_DeploymentId()
		System.String DeploymentId = this.<DeploymentId>k__BackingField
		return DeploymentId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void set_DeploymentId(System.String value)
		this.<DeploymentId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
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

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<ProductUserId>k__BackingField = other

		    T value4 = .Value
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsAccountInfoPresent>k__BackingField = boolean3

		    T value5 = .Value
		      = .
		    this.<AccountIdType>k__BackingField = value5

		    T value6 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<AccountId>k__BackingField = other

		    T value7 = .Value
		      = .
		      = .
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Platform>k__BackingField = other

		    T value8 = .Value
		      = .
		      = .

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DeviceType>k__BackingField = other

		    T value9 = .Value
		      = .
		      = .

		    System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientId>k__BackingField = other

		    T value10 = .Value
		      = .

		    System.Boolean boolean8 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ProductId>k__BackingField = other

		    T value11 = .Value
		      = .

		    System.Boolean boolean9 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<SandboxId>k__BackingField = other

		    T value12 = .Value

		    System.Boolean boolean10 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DeploymentId>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1826E2550
            endif
		endif
        

		this.Set()
		return

		INSN_1826E2550:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


