Type: NetConnectionStatistics


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnectionStatistics
	System.Void .ctor(Lidgren.Network.NetConnection conn)

		base..ctor()
		this.m_connection = conn
		ulong local3 = 0
		this.m_sentPackets = local3
		this.m_receivedPackets = local3
		this.m_sentMessages = local3
		this.m_receivedMessages = local3
		this.m_receivedFragments = local3
		this.m_sentBytes = local3
		this.m_receivedBytes = local3
		this.m_resentMessagesDueToDelay = local3
		this.m_resentMessagesDueToHole = local3
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnectionStatistics
	System.Void Reset()
		ulong local1 = 0
		this.m_sentPackets = local1
		this.m_receivedPackets = local1
		this.m_sentMessages = local1
		this.m_receivedMessages = local1
		this.m_receivedFragments = local1
		this.m_sentBytes = local1
		this.m_receivedBytes = local1
		this.m_resentMessagesDueToDelay = local1
		this.m_resentMessagesDueToHole = local1
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnectionStatistics
	System.Void PacketSent(System.Int32 numBytes, System.Int32 numMessages)
		numBytes = numMessages
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnectionStatistics
	System.Void PacketReceived(System.Int32 numBytes, System.Int32 numMessages, System.Int32 numFragments)
		numBytes = numMessages
		numBytes = numFragments
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnectionStatistics
	System.Void MessageResent(Lidgren.Network.MessageResendReason reason)

		if (reason != 0)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnectionStatistics
	System.Void MessageDropped()
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetConnectionStatistics
	System.String ToString()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		Lidgren.Network.NetConnection m_connection = this.m_connection

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Current MTU: ", string) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string2) //(String value)
		System.Int64 local13 = 7
		System.String[] local14 = new System.String[7]

		if ("Sent " != 0)

		    if ("Sent " == 0)
                goto INSN_1850BAD1D
            endif
		endif
        
		local14[0] = "Sent "

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_1850BA638
        endif

		if (string3 == 0)
            goto INSN_1850BAD3D
        endif

		INSN_1850BA638:
		local14[1] = string3

		if (" bytes in " == 0)
            goto INSN_1850BA67C
        endif

		if (" bytes in " == 0)
            goto INSN_1850BAD5D
        endif

		INSN_1850BA67C:
		local14[2] = " bytes in "

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_1850BA6C0
        endif

		if (string4 == 0)
            goto INSN_1850BAD7D
        endif

		INSN_1850BA6C0:
		local14[3] = string4

		if (" messages in " == 0)
            goto INSN_1850BA704
        endif

		if (" messages in " == 0)
            goto INSN_1850BAD9D
        endif

		INSN_1850BA704:
		local14[4] = " messages in "

		System.String string5 = .ToString()

		if (string5 == 0)
            goto INSN_1850BA748
        endif

		if (string5 == 0)
            goto INSN_1850BADBD
        endif

		INSN_1850BA748:
		local14[5] = string5

		if (" packets" == 0)
            goto INSN_1850BA78C
        endif

		if (" packets" == 0)
            goto INSN_1850BADDD
        endif

		INSN_1850BA78C:
		local14[6] = " packets"

		System.String string6 = System.String.Concat(local14) //(String[] values)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string6) //(String value)
		System.Int64 local25 = 9
		System.String[] local26 = new System.String[9]

		if ("Received " == 0)
            goto INSN_1850BA805
        endif

		if ("Received " == 0)
            goto INSN_1850BADFD
        endif

		INSN_1850BA805:
		local26[0] = "Received "

		System.String string7 = .ToString()

		if (string7 == 0)
            goto INSN_1850BA849
        endif

		if (string7 == 0)
            goto INSN_1850BAE1D
        endif

		INSN_1850BA849:
		local26[1] = string7

		if (" bytes in " == 0)
            goto INSN_1850BA88D
        endif

		if (" bytes in " == 0)
            goto INSN_1850BAE3D
        endif

		INSN_1850BA88D:
		local26[2] = " bytes in "

		System.String string8 = .ToString()

		if (string8 == 0)
            goto INSN_1850BA8D1
        endif

		if (string8 == 0)
            goto INSN_1850BAE5D
        endif

		INSN_1850BA8D1:
		local26[3] = string8

		if (" messages (of which " == 0)
            goto INSN_1850BA915
        endif

		if (" messages (of which " == 0)
            goto INSN_1850BAE7D
        endif

		INSN_1850BA915:
		local26[4] = " messages (of which "

		System.String string9 = .ToString()

		if (string9 == 0)
            goto INSN_1850BA959
        endif

		if (string9 == 0)
            goto INSN_1850BAE9D
        endif

		INSN_1850BA959:
		local26[5] = string9

		if (" fragments) in " == 0)
            goto INSN_1850BA99D
        endif

		if (" fragments) in " == 0)
            goto INSN_1850BAEBD
        endif

		INSN_1850BA99D:
		local26[6] = " fragments) in "

		System.String string10 = .ToString()

		if (string10 == 0)
            goto INSN_1850BA9E1
        endif

		if (string10 == 0)
            goto INSN_1850BAEDD
        endif

		INSN_1850BA9E1:
		local26[7] = string10

		if (" packets" == 0)
            goto INSN_1850BAA25
        endif

		if (" packets" == 0)
            goto INSN_1850BAEFD
        endif

		INSN_1850BAA25:
		local26[8] = " packets"

		System.String string11 = System.String.Concat(local26) //(String[] values)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string11) //(String value)

		System.String string12 = .ToString()

		System.String string13 = System.String.Concat("Dropped ", string12, " messages (dupes/late/early)") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string13) //(String value)

		if (this.m_resentMessagesDueToDelay <= constant139)
            goto INSN_1850BAABA
        endif

		System.String string14 = .ToString()

		System.String string15 = System.String.Concat("Resent messages (delay): ", string14) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string15) //(String value)

		INSN_1850BAABA:

		if (this.m_resentMessagesDueToHole <= constant142)
            goto INSN_1850BAAEC
        endif

		System.String string16 = .ToString()

		System.String string17 = System.String.Concat("Resent messages (holes): ", string16) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string17) //(String value)

		INSN_1850BAAEC:
		Lidgren.Network.NetConnection m_connection2 = this.m_connection
		Lidgren.Network.NetSenderChannelBase[] m_sendChannels = m_connection2.m_sendChannels
		ulong local59 = 0
		ulong local60 = 0
		System.Int32 length = m_sendChannels.Length

		if (local60 >= length)
            goto INSN_1850BABB9
        endif
		Lidgren.Network.NetSenderChannelBase netSenderChannelBase = m_sendChannels[local59]

		if (netSenderChannelBase == 0)
            goto INSN_1850BABB0
        endif
		ulong local63 = 0

		System.Int32 queuedSendsCount = netSenderChannelBase.QueuedSendsCount

		if (netSenderChannelBase == 0)
            goto INSN_1850BABB0
        endif
		ulong local66 = 0
		  = netSenderChannelBase.
		  = local63.

		if (local66 >= queuedSendsCount)
            goto INSN_1850BABB0
        endif

		if ( == 0)
            goto INSN_1850BABAC
        endif
		local2 += 1

		INSN_1850BABAC:
		local66 += 1

		INSN_1850BABB0:
		local59 += 1

		INSN_1850BABB9:
		Lidgren.Network.NetConnection m_connection3 = this.m_connection
		ulong local68 = 0
		Lidgren.Network.NetReceiverChannelBase[] m_receiveChannels = m_connection3.m_receiveChannels
		ulong local70 = 0
		ulong local71 = 0
		System.Int32 length2 = m_receiveChannels.Length

		if (local71 >= length2)
            goto INSN_1850BAC64
        endif
		Lidgren.Network.NetReceiverChannelBase netReceiverChannelBase = m_receiveChannels[local70]

		if (netReceiverChannelBase == 0)
            goto INSN_1850BAC5C
        endif

		if (netReceiverChannelBase == 0)
            goto INSN_1850BAC5C
        endif
		ulong local75 = 0
		  = netReceiverChannelBase.
		  = local63.

		if (local75 >= netReceiverChannelBase)
            goto INSN_1850BAC5C
        endif

		if ( == 0)
            goto INSN_1850BAC58
        endif
		local68 += 1

		INSN_1850BAC58:
		local75 += 1

		INSN_1850BAC5C:
		local70 += 1

		INSN_1850BAC64:

		System.String string18 = .ToString()

		System.String string19 = System.String.Concat("Unsent messages: ", string18) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine(string19) //(String value)

		System.String string20 = .ToString()

		System.String string21 = System.String.Concat("Stored messages: ", string20) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder9 = stringBuilder.AppendLine(string21) //(String value)

		System.String string22 = .ToString()

		System.String string23 = System.String.Concat("Withheld messages: ", string22) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder10 = stringBuilder.AppendLine(string23) //(String value)

		System.String string24 = stringBuilder.ToString()
		return string24
		throw new System.NullReferenceException()

		INSN_1850BAD1D:

		INSN_1850BAD3D:

		INSN_1850BAD5D:

		INSN_1850BAD7D:

		INSN_1850BAD9D:

		INSN_1850BADBD:

		INSN_1850BADDD:

		INSN_1850BADFD:

		INSN_1850BAE1D:

		INSN_1850BAE3D:

		INSN_1850BAE5D:

		INSN_1850BAE7D:

		INSN_1850BAE9D:

		INSN_1850BAEBD:

		INSN_1850BAEDD:

		INSN_1850BAEFD:


