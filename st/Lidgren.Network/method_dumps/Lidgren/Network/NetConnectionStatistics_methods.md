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
                goto INSN_1839842AD
            endif
		endif
        
		local14[0] = "Sent "

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_183983BC8
        endif

		if (string3 == 0)
            goto INSN_1839842CD
        endif

		INSN_183983BC8:
		local14[1] = string3

		if (" bytes in " == 0)
            goto INSN_183983C0C
        endif

		if (" bytes in " == 0)
            goto INSN_1839842ED
        endif

		INSN_183983C0C:
		local14[2] = " bytes in "

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_183983C50
        endif

		if (string4 == 0)
            goto INSN_18398430D
        endif

		INSN_183983C50:
		local14[3] = string4

		if (" messages in " == 0)
            goto INSN_183983C94
        endif

		if (" messages in " == 0)
            goto INSN_18398432D
        endif

		INSN_183983C94:
		local14[4] = " messages in "

		System.String string5 = .ToString()

		if (string5 == 0)
            goto INSN_183983CD8
        endif

		if (string5 == 0)
            goto INSN_18398434D
        endif

		INSN_183983CD8:
		local14[5] = string5

		if (" packets" == 0)
            goto INSN_183983D1C
        endif

		if (" packets" == 0)
            goto INSN_18398436D
        endif

		INSN_183983D1C:
		local14[6] = " packets"

		System.String string6 = System.String.Concat(local14) //(String[] values)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string6) //(String value)
		System.Int64 local25 = 9
		System.String[] local26 = new System.String[9]

		if ("Received " == 0)
            goto INSN_183983D95
        endif

		if ("Received " == 0)
            goto INSN_18398438D
        endif

		INSN_183983D95:
		local26[0] = "Received "

		System.String string7 = .ToString()

		if (string7 == 0)
            goto INSN_183983DD9
        endif

		if (string7 == 0)
            goto INSN_1839843AD
        endif

		INSN_183983DD9:
		local26[1] = string7

		if (" bytes in " == 0)
            goto INSN_183983E1D
        endif

		if (" bytes in " == 0)
            goto INSN_1839843CD
        endif

		INSN_183983E1D:
		local26[2] = " bytes in "

		System.String string8 = .ToString()

		if (string8 == 0)
            goto INSN_183983E61
        endif

		if (string8 == 0)
            goto INSN_1839843ED
        endif

		INSN_183983E61:
		local26[3] = string8

		if (" messages (of which " == 0)
            goto INSN_183983EA5
        endif

		if (" messages (of which " == 0)
            goto INSN_18398440D
        endif

		INSN_183983EA5:
		local26[4] = " messages (of which "

		System.String string9 = .ToString()

		if (string9 == 0)
            goto INSN_183983EE9
        endif

		if (string9 == 0)
            goto INSN_18398442D
        endif

		INSN_183983EE9:
		local26[5] = string9

		if (" fragments) in " == 0)
            goto INSN_183983F2D
        endif

		if (" fragments) in " == 0)
            goto INSN_18398444D
        endif

		INSN_183983F2D:
		local26[6] = " fragments) in "

		System.String string10 = .ToString()

		if (string10 == 0)
            goto INSN_183983F71
        endif

		if (string10 == 0)
            goto INSN_18398446D
        endif

		INSN_183983F71:
		local26[7] = string10

		if (" packets" == 0)
            goto INSN_183983FB5
        endif

		if (" packets" == 0)
            goto INSN_18398448D
        endif

		INSN_183983FB5:
		local26[8] = " packets"

		System.String string11 = System.String.Concat(local26) //(String[] values)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string11) //(String value)

		System.String string12 = .ToString()

		System.String string13 = System.String.Concat("Dropped ", string12, " messages (dupes/late/early)") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string13) //(String value)

		if (this.m_resentMessagesDueToDelay <= constant139)
            goto INSN_18398404A
        endif

		System.String string14 = .ToString()

		System.String string15 = System.String.Concat("Resent messages (delay): ", string14) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string15) //(String value)

		INSN_18398404A:

		if (this.m_resentMessagesDueToHole <= constant142)
            goto INSN_18398407C
        endif

		System.String string16 = .ToString()

		System.String string17 = System.String.Concat("Resent messages (holes): ", string16) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string17) //(String value)

		INSN_18398407C:
		Lidgren.Network.NetConnection m_connection2 = this.m_connection
		Lidgren.Network.NetSenderChannelBase[] m_sendChannels = m_connection2.m_sendChannels
		ulong local59 = 0
		ulong local60 = 0
		System.Int32 length = m_sendChannels.Length

		if (local60 >= length)
            goto INSN_183984149
        endif
		Lidgren.Network.NetSenderChannelBase netSenderChannelBase = m_sendChannels[local59]

		if (netSenderChannelBase == 0)
            goto INSN_183984140
        endif
		ulong local63 = 0

		System.Int32 queuedSendsCount = netSenderChannelBase.QueuedSendsCount

		if (netSenderChannelBase == 0)
            goto INSN_183984140
        endif
		ulong local66 = 0
		  = netSenderChannelBase.
		  = local63.

		if (local66 >= queuedSendsCount)
            goto INSN_183984140
        endif

		if ( == 0)
            goto INSN_18398413C
        endif
		local2 += 1

		INSN_18398413C:
		local66 += 1

		INSN_183984140:
		local59 += 1

		INSN_183984149:
		Lidgren.Network.NetConnection m_connection3 = this.m_connection
		ulong local68 = 0
		Lidgren.Network.NetReceiverChannelBase[] m_receiveChannels = m_connection3.m_receiveChannels
		ulong local70 = 0
		ulong local71 = 0
		System.Int32 length2 = m_receiveChannels.Length

		if (local71 >= length2)
            goto INSN_1839841F4
        endif
		Lidgren.Network.NetReceiverChannelBase netReceiverChannelBase = m_receiveChannels[local70]

		if (netReceiverChannelBase == 0)
            goto INSN_1839841EC
        endif

		if (netReceiverChannelBase == 0)
            goto INSN_1839841EC
        endif
		ulong local75 = 0
		  = netReceiverChannelBase.
		  = local63.

		if (local75 >= netReceiverChannelBase)
            goto INSN_1839841EC
        endif

		if ( == 0)
            goto INSN_1839841E8
        endif
		local68 += 1

		INSN_1839841E8:
		local75 += 1

		INSN_1839841EC:
		local70 += 1

		INSN_1839841F4:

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

		INSN_1839842AD:

		INSN_1839842CD:

		INSN_1839842ED:

		INSN_18398430D:

		INSN_18398432D:

		INSN_18398434D:

		INSN_18398436D:

		INSN_18398438D:

		INSN_1839843AD:

		INSN_1839843CD:

		INSN_1839843ED:

		INSN_18398440D:

		INSN_18398442D:

		INSN_18398444D:

		INSN_18398446D:

		INSN_18398448D:


