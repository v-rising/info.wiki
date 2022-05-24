Type: QueryOwnershipCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	Epic.OnlineServices.Ecom.ItemOwnership[] get_ItemOwnership()
		Epic.OnlineServices.Ecom.ItemOwnership[] ItemOwnership = this.<ItemOwnership>k__BackingField
		return ItemOwnership



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Void set_ItemOwnership(Epic.OnlineServices.Ecom.ItemOwnership[] value)
		this.<ItemOwnership>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<LocalUserId>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.ItemOwnershipInternal, Epic.OnlineServices.Ecom.ItemOwnership>()
		    this.<ItemOwnership>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184AF70D9
            endif
		endif
        

		this.Set()
		return

		INSN_184AF70D9:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


