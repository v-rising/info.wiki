Type: SendPacketOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void set_RemoteUserId(Epic.OnlineServices.ProductUserId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void set_SocketId(Epic.OnlineServices.P2P.SocketId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.SocketIdInternal, Epic.OnlineServices.P2P.SocketId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void set_Channel(System.Byte value)
		this.m_Channel = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void set_Data(System.Byte[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Byte>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void set_AllowDelayedDelivery(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void set_Reliability(Epic.OnlineServices.P2P.PacketReliability value)
		this.m_Reliability = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void Set(Epic.OnlineServices.P2P.SendPacketOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.P2P.SocketId SocketId = other.<SocketId>k__BackingField

		    this.SocketId = SocketId
		    System.Byte Channel = other.<Channel>k__BackingField
		    this.m_Channel = Channel
		    System.Byte[] Data = other.<Data>k__BackingField

		    this.Data = Data

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.P2P.PacketReliability Reliability = other.<Reliability>k__BackingField
		    this.m_Reliability = Reliability
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other != 0)
            goto INSN_182E5E985
        endif

		INSN_182E5E985:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.SendPacketOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


