Type: NetPeerStatistics


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.Void .ctor(Lidgren.Network.NetPeer peer)

		base.FlushToDisk()
		this.m_peer = peer
		ulong local3 = 0
		this.m_sentPackets = local3
		this.m_sentMessages = local3
		this.m_receivedFragments = local3
		this.m_receivedBytes = local3
		this.m_bytesAllocated = local3
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.Void Reset()
		ulong local1 = 0
		this.m_sentPackets = local1
		this.m_sentMessages = local1
		this.m_receivedFragments = local1
		this.m_receivedBytes = local1
		this.m_bytesAllocated = local1
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.Int32 get_SentPackets()
		System.Int32 m_sentPackets = this.m_sentPackets
		return m_sentPackets



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.Int32 get_ReceivedPackets()
		System.Int32 m_receivedPackets = this.m_receivedPackets
		return m_receivedPackets



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.Int32 get_SentBytes()
		System.Int32 m_sentBytes = this.m_sentBytes
		return m_sentBytes



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.Int32 get_ReceivedBytes()
		System.Int32 m_receivedBytes = this.m_receivedBytes
		return m_receivedBytes



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.Void PacketSent(System.Int32 numBytes, System.Int32 numMessages)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.Void PacketReceived(System.Int32 numBytes, System.Int32 numMessages, System.Int32 numFragments)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerStatistics
	System.String ToString()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		Lidgren.Network.NetPeer m_peer = this.m_peer
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = m_peer.m_connections
		System.Int32 _size = m_connections._size

		System.String string = .ToString()

		System.String string2 = System.String.Concat(string, " connections") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string2) //(String value)
		System.Int64 local13 = 7
		System.String[] local14 = new System.String[7]

		if ("Sent " != 0)

		    if ("Sent " == 0)
                goto INSN_1850C0DE5
            endif
		endif
        
		local14[0] = "Sent "

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_1850C07A2
        endif

		if (string3 == 0)
            goto INSN_1850C0E05
        endif

		INSN_1850C07A2:
		local14[1] = string3

		if (" bytes in " == 0)
            goto INSN_1850C07E6
        endif

		if (" bytes in " == 0)
            goto INSN_1850C0E25
        endif

		INSN_1850C07E6:
		local14[2] = " bytes in "

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_1850C082A
        endif

		if (string4 == 0)
            goto INSN_1850C0E45
        endif

		INSN_1850C082A:
		local14[3] = string4

		if (" messages in " == 0)
            goto INSN_1850C086E
        endif

		if (" messages in " == 0)
            goto INSN_1850C0E65
        endif

		INSN_1850C086E:
		local14[4] = " messages in "

		System.String string5 = .ToString()

		if (string5 == 0)
            goto INSN_1850C08B2
        endif

		if (string5 == 0)
            goto INSN_1850C0E85
        endif

		INSN_1850C08B2:
		local14[5] = string5

		if (" packets" == 0)
            goto INSN_1850C08F6
        endif

		if (" packets" == 0)
            goto INSN_1850C0EA5
        endif

		INSN_1850C08F6:
		local14[6] = " packets"

		System.String string6 = System.String.Concat(local14) //(String[] values)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string6) //(String value)
		System.Int64 local25 = 9
		System.String[] local26 = new System.String[9]

		if ("Received " == 0)
            goto INSN_1850C096F
        endif

		if ("Received " == 0)
            goto INSN_1850C0EC5
        endif

		INSN_1850C096F:
		local26[0] = "Received "

		System.String string7 = .ToString()

		if (string7 == 0)
            goto INSN_1850C09B3
        endif

		if (string7 == 0)
            goto INSN_1850C0EE5
        endif

		INSN_1850C09B3:
		local26[1] = string7

		if (" bytes in " == 0)
            goto INSN_1850C09F7
        endif

		if (" bytes in " == 0)
            goto INSN_1850C0F05
        endif

		INSN_1850C09F7:
		local26[2] = " bytes in "

		System.String string8 = .ToString()

		if (string8 == 0)
            goto INSN_1850C0A3B
        endif

		if (string8 == 0)
            goto INSN_1850C0F25
        endif

		INSN_1850C0A3B:
		local26[3] = string8

		if (" messages (of which " == 0)
            goto INSN_1850C0A7F
        endif

		if (" messages (of which " == 0)
            goto INSN_1850C0F45
        endif

		INSN_1850C0A7F:
		local26[4] = " messages (of which "

		System.String string9 = .ToString()

		if (string9 == 0)
            goto INSN_1850C0AC3
        endif

		if (string9 == 0)
            goto INSN_1850C0F65
        endif

		INSN_1850C0AC3:
		local26[5] = string9

		if (" fragments) in " == 0)
            goto INSN_1850C0B07
        endif

		if (" fragments) in " == 0)
            goto INSN_1850C0F85
        endif

		INSN_1850C0B07:
		local26[6] = " fragments) in "

		System.String string10 = .ToString()

		if (string10 == 0)
            goto INSN_1850C0B4B
        endif

		if (string10 == 0)
            goto INSN_1850C0FA5
        endif

		INSN_1850C0B4B:
		local26[7] = string10

		if (" packets" == 0)
            goto INSN_1850C0B8F
        endif

		if (" packets" == 0)
            goto INSN_1850C0FC5
        endif

		INSN_1850C0B8F:
		local26[8] = " packets"

		System.String string11 = System.String.Concat(local26) //(String[] values)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string11) //(String value)

		System.String string12 = .ToString()

		System.String string13 = System.String.Concat("Storage allocated ", string12, " bytes") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string13) //(String value)
		Lidgren.Network.NetPeer m_peer2 = this.m_peer

		if (m_peer2.m_storagePool == 0)
            goto INSN_1850C0DB6
        endif
		System.Int64 local46 = 5
		System.String[] local47 = new System.String[5]

		if ("Recycled pool " == 0)
            goto INSN_1850C0C55
        endif

		if ("Recycled pool " == 0)
            goto INSN_1850C0FE5
        endif

		INSN_1850C0C55:
		local47[0] = "Recycled pool "
		Lidgren.Network.NetPeer m_peer3 = this.m_peer

		System.String string14 = .ToString()

		if (string14 == 0)
            goto INSN_1850C0CA9
        endif

		if (string14 == 0)
            goto INSN_1850C1005
        endif

		INSN_1850C0CA9:
		local47[1] = string14

		if (" bytes (" == 0)
            goto INSN_1850C0CED
        endif

		if (" bytes (" == 0)
            goto INSN_1850C1025
        endif

		INSN_1850C0CED:
		local47[2] = " bytes ("
		Lidgren.Network.NetPeer m_peer4 = this.m_peer

		System.String string15 = .ToString()

		if (string15 == 0)
            goto INSN_1850C0D41
        endif

		if (string15 == 0)
            goto INSN_1850C1045
        endif

		INSN_1850C0D41:
		local47[3] = string15

		if (" entries)" == 0)
            goto INSN_1850C0D85
        endif

		if (" entries)" == 0)
            goto INSN_1850C1065
        endif

		INSN_1850C0D85:
		local47[4] = " entries)"

		System.String string16 = System.String.Concat(local47) //(String[] values)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string16) //(String value)

		INSN_1850C0DB6:

		System.String string17 = stringBuilder.ToString()
		return string17
		throw new System.NullReferenceException()

		INSN_1850C0DE5:

		INSN_1850C0E05:

		INSN_1850C0E25:

		INSN_1850C0E45:

		INSN_1850C0E65:

		INSN_1850C0E85:

		INSN_1850C0EA5:

		INSN_1850C0EC5:

		INSN_1850C0EE5:

		INSN_1850C0F05:

		INSN_1850C0F25:

		INSN_1850C0F45:

		INSN_1850C0F65:

		INSN_1850C0F85:

		INSN_1850C0FA5:

		INSN_1850C0FC5:

		INSN_1850C0FE5:

		INSN_1850C1005:

		INSN_1850C1025:

		INSN_1850C1045:

		INSN_1850C1065:


