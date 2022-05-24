Type: OnPeerConnectionEstablishedInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		Epic.OnlineServices.ProductUserId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	Epic.OnlineServices.ProductUserId get_RemoteUserId()
		Epic.OnlineServices.ProductUserId RemoteUserId = this.<RemoteUserId>k__BackingField
		return RemoteUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Void set_RemoteUserId(Epic.OnlineServices.ProductUserId value)
		this.<RemoteUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	Epic.OnlineServices.P2P.SocketId get_SocketId()
		Epic.OnlineServices.P2P.SocketId SocketId = this.<SocketId>k__BackingField
		return SocketId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Void set_SocketId(Epic.OnlineServices.P2P.SocketId value)
		this.<SocketId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	Epic.OnlineServices.P2P.ConnectionEstablishedType get_ConnectionType()
		Epic.OnlineServices.P2P.ConnectionEstablishedType ConnectionType = this.<ConnectionType>k__BackingField
		return ConnectionType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Void set_ConnectionType(Epic.OnlineServices.P2P.ConnectionEstablishedType value)
		this.<ConnectionType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    if (constant7 == 0)
		    endif
            
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<LocalUserId>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<RemoteUserId>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.P2P.SocketIdInternal, Epic.OnlineServices.P2P.SocketId>()
		    this.<SocketId>k__BackingField = other

		    T value5 = .Value
		    this.<ConnectionType>k__BackingField = value5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1835DF039
            endif
		endif
        

		this.Set()
		return

		INSN_1835DF039:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo
	System.Void .ctor()

		base..ctor()
		return


