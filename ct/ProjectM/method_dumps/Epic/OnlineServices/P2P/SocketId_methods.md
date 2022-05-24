Type: SocketId


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SocketId
	System.String get_SocketName()
		System.String SocketName = this.<SocketName>k__BackingField
		return SocketName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SocketId
	System.Void set_SocketName(System.String value)
		this.<SocketName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SocketId
	System.Void Set(System.Nullable`1<Epic.OnlineServices.P2P.SocketIdInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<SocketName>k__BackingField = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SocketId
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_181E28C29
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<SocketName>k__BackingField = SocketIdInternal
		return

		INSN_181E28C29:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SocketId
	System.Void .ctor()

		base..ctor()
		return


