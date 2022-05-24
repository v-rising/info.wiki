Type: OnCustomInviteReceivedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	Epic.OnlineServices.ProductUserId get_TargetUserId()
		Epic.OnlineServices.ProductUserId TargetUserId = this.<TargetUserId>k__BackingField
		return TargetUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Void set_TargetUserId(Epic.OnlineServices.ProductUserId value)
		this.<TargetUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.String get_CustomInviteId()
		System.String CustomInviteId = this.<CustomInviteId>k__BackingField
		return CustomInviteId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Void set_CustomInviteId(System.String value)
		this.<CustomInviteId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.String get_Payload()
		System.String Payload = this.<Payload>k__BackingField
		return Payload



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Void set_Payload(System.String value)
		this.<Payload>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<TargetUserId>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<CustomInviteId>k__BackingField = other

		    T value5 = .Value

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Payload>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184D23109
            endif
		endif
        

		this.Set()
		return

		INSN_184D23109:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


