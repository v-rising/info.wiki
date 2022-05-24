Type: OnIncomingPacketQueueFullInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.UInt64 get_PacketQueueMaxSizeBytes()
		System.UInt64 PacketQueueMaxSizeBytes = this.<PacketQueueMaxSizeBytes>k__BackingField
		return PacketQueueMaxSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void set_PacketQueueMaxSizeBytes(System.UInt64 value)
		this.<PacketQueueMaxSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.UInt64 get_PacketQueueCurrentSizeBytes()
		System.UInt64 PacketQueueCurrentSizeBytes = this.<PacketQueueCurrentSizeBytes>k__BackingField
		return PacketQueueCurrentSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void set_PacketQueueCurrentSizeBytes(System.UInt64 value)
		this.<PacketQueueCurrentSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	Epic.OnlineServices.ProductUserId get_OverflowPacketLocalUserId()
		Epic.OnlineServices.ProductUserId OverflowPacketLocalUserId = this.<OverflowPacketLocalUserId>k__BackingField
		return OverflowPacketLocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void set_OverflowPacketLocalUserId(Epic.OnlineServices.ProductUserId value)
		this.<OverflowPacketLocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Byte get_OverflowPacketChannel()
		System.Byte OverflowPacketChannel = this.<OverflowPacketChannel>k__BackingField
		return OverflowPacketChannel



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void set_OverflowPacketChannel(System.Byte value)
		this.<OverflowPacketChannel>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.UInt32 get_OverflowPacketSizeBytes()
		System.UInt32 OverflowPacketSizeBytes = this.<OverflowPacketSizeBytes>k__BackingField
		return OverflowPacketSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void set_OverflowPacketSizeBytes(System.UInt32 value)
		this.<OverflowPacketSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value

		    T value3 = .Value
		      = .

		    T value4 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		    this.<OverflowPacketLocalUserId>k__BackingField = other

		    T value5 = .Value
		    this.<OverflowPacketChannel>k__BackingField = value5

		    T value6 = .Value
		    this.<OverflowPacketSizeBytes>k__BackingField = value6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1835DD10F
            endif
		endif
        

		T value = .Value
		  = .
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnIncomingPacketQueueFullInfoInternal

		T value2 = .Value

		T value3 = .Value
		  = .

		T value4 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		this.<OverflowPacketLocalUserId>k__BackingField = OnIncomingPacketQueueFullInfoInternal

		T value5 = .Value
		this.<OverflowPacketChannel>k__BackingField = value5

		T value6 = .Value
		this.<OverflowPacketSizeBytes>k__BackingField = value6
		return

		INSN_1835DD10F:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo
	System.Void .ctor()

		base..ctor()
		return


