Type: NetIncomingMessage


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	Lidgren.Network.NetIncomingMessageType get_MessageType()
		Lidgren.Network.NetIncomingMessageType m_incomingMessageType = this.m_incomingMessageType
		return m_incomingMessageType



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	Lidgren.Network.NetDeliveryMethod get_DeliveryMethod()
		Lidgren.Network.NetMessageType m_receivedMessageType = this.m_receivedMessageType

		Lidgren.Network.NetDeliveryMethod deliveryMethod = Lidgren.Network.NetUtility.GetDeliveryMethod(m_receivedMessageType) //(NetMessageType mtp)
		return deliveryMethod



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	System.Int32 get_SequenceChannel()
		Lidgren.Network.NetMessageType m_receivedMessageType = this.m_receivedMessageType

		Lidgren.Network.NetDeliveryMethod deliveryMethod = Lidgren.Network.NetUtility.GetDeliveryMethod(m_receivedMessageType) //(NetMessageType mtp)
		m_receivedMessageType -= deliveryMethod
		return m_receivedMessageType



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	System.Net.IPEndPoint get_SenderEndPoint()
		System.Net.IPEndPoint m_senderEndPoint = this.m_senderEndPoint
		return m_senderEndPoint



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	Lidgren.Network.NetConnection get_SenderConnection()
		Lidgren.Network.NetConnection m_senderConnection = this.m_senderConnection
		return m_senderConnection



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	System.Double get_ReceiveTime()
		return 



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	System.Void .ctor(Lidgren.Network.NetIncomingMessageType tp)
		System.Int32 local2 = tp.value__

		base..ctor()
		this.m_incomingMessageType = local2
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	System.Void Reset()
		ulong local1 = 0
		this.m_receivedMessageType = 128
		this.m_readPosition = local1
		this.m_senderConnection = local1
		this.m_bitLength = local1
		this.m_isFragment = local1
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	System.Boolean Decrypt(Lidgren.Network.NetEncryption encryption)

		System.Boolean boolean = encryption.Decrypt(this) //(NetIncomingMessage msg)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	System.Double ReadTime(System.Boolean highPrecision)
		Lidgren.Network.NetConnection m_senderConnection = this.m_senderConnection

		if (highPrecision != False)

		    System.Double double = base.ReadDouble()
		else

		    System.Single single = base.ReadSingle()
		endif
        

		if (m_senderConnection == 0)
            goto INSN_183988A92
        endif
		return single

		INSN_183988A92:
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Cannot call ReadTime() on message without a connected sender (ie. unconnected messages)") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetIncomingMessage
	System.String ToString()
		System.Int64 local1 = 5
		System.String[] local3 = new System.String[5]

		if ("[NetIncomingMessage #" != 0)

		    if ("[NetIncomingMessage #" == 0)
                goto INSN_183988D19
            endif
		endif
        
		local3[0] = "[NetIncomingMessage #"

		System.String string = .ToString()

		if (string == 0)
            goto INSN_183988C06
        endif

		if (string == 0)
            goto INSN_183988D39
        endif

		INSN_183988C06:
		local3[1] = string

		if (" " == 0)
            goto INSN_183988C4A
        endif

		if (" " == 0)
            goto INSN_183988D59
        endif

		INSN_183988C4A:
		local3[2] = " "
		System.Int32 m_bitLength = this.m_bitLength
		m_bitLength += 7

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_183988C9C
        endif

		if (string2 == 0)
            goto INSN_183988D79
        endif

		INSN_183988C9C:
		local3[3] = string2

		if (" bytes]" == 0)
            goto INSN_183988CE0
        endif

		if (" bytes]" == 0)
            goto INSN_183988D99
        endif

		INSN_183988CE0:
		local3[4] = " bytes]"

		System.String string3 = System.String.Concat(local3) //(String[] values)
		return string3
		throw new System.NullReferenceException()

		INSN_183988D19:

		INSN_183988D39:

		INSN_183988D59:

		INSN_183988D79:

		INSN_183988D99:


