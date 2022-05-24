Type: OnQueryNATTypeCompleteInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	Epic.OnlineServices.P2P.NATType get_NATType()
		Epic.OnlineServices.P2P.NATType NATType = this.<NATType>k__BackingField
		return NATType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	System.Void set_NATType(Epic.OnlineServices.P2P.NATType value)
		this.<NATType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local5

		    T value3 = .Value
		    this.<NATType>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1835E0A3B
            endif
		endif
        

		T value = .Value

		T value2 = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnQueryNATTypeCompleteInfoInternal

		T value3 = .Value
		this.<NATType>k__BackingField = value3
		return

		INSN_1835E0A3B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo
	System.Void .ctor()

		base..ctor()
		return


