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

		if (constant1 == 0)
		endif
        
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

		if ("Sent " == 0)
            goto INSN_183989CFE
        endif

		if ("Sent " == 0)
            goto INSN_18398A385
        endif

		INSN_183989CFE:
		local14[0] = "Sent "

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_183989D42
        endif

		if (string3 == 0)
            goto INSN_18398A3A5
        endif

		INSN_183989D42:
		local14[1] = string3

		if (" bytes in " == 0)
            goto INSN_183989D86
        endif

		if (" bytes in " == 0)
            goto INSN_18398A3C5
        endif

		INSN_183989D86:
		local14[2] = " bytes in "

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_183989DCA
        endif

		if (string4 == 0)
            goto INSN_18398A3E5
        endif

		INSN_183989DCA:
		local14[3] = string4

		if (" messages in " == 0)
            goto INSN_183989E0E
        endif

		if (" messages in " == 0)
            goto INSN_18398A405
        endif

		INSN_183989E0E:
		local14[4] = " messages in "

		System.String string5 = .ToString()

		if (string5 == 0)
            goto INSN_183989E52
        endif

		if (string5 == 0)
            goto INSN_18398A425
        endif

		INSN_183989E52:
		local14[5] = string5

		if (" packets" == 0)
            goto INSN_183989E96
        endif

		if (" packets" == 0)
            goto INSN_18398A445
        endif

		INSN_183989E96:
		local14[6] = " packets"

		System.String string6 = System.String.Concat(local14) //(String[] values)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string6) //(String value)
		System.Int64 local25 = 9
		System.String[] local26 = new System.String[9]

		if ("Received " == 0)
            goto INSN_183989F0F
        endif

		if ("Received " == 0)
            goto INSN_18398A465
        endif

		INSN_183989F0F:
		local26[0] = "Received "

		System.String string7 = .ToString()

		if (string7 == 0)
            goto INSN_183989F53
        endif

		if (string7 == 0)
            goto INSN_18398A485
        endif

		INSN_183989F53:
		local26[1] = string7

		if (" bytes in " == 0)
            goto INSN_183989F97
        endif

		if (" bytes in " == 0)
            goto INSN_18398A4A5
        endif

		INSN_183989F97:
		local26[2] = " bytes in "

		System.String string8 = .ToString()

		if (string8 == 0)
            goto INSN_183989FDB
        endif

		if (string8 == 0)
            goto INSN_18398A4C5
        endif

		INSN_183989FDB:
		local26[3] = string8

		if (" messages (of which " == 0)
            goto INSN_18398A01F
        endif

		if (" messages (of which " == 0)
            goto INSN_18398A4E5
        endif

		INSN_18398A01F:
		local26[4] = " messages (of which "

		System.String string9 = .ToString()

		if (string9 == 0)
            goto INSN_18398A063
        endif

		if (string9 == 0)
            goto INSN_18398A505
        endif

		INSN_18398A063:
		local26[5] = string9

		if (" fragments) in " == 0)
            goto INSN_18398A0A7
        endif

		if (" fragments) in " == 0)
            goto INSN_18398A525
        endif

		INSN_18398A0A7:
		local26[6] = " fragments) in "

		System.String string10 = .ToString()

		if (string10 == 0)
            goto INSN_18398A0EB
        endif

		if (string10 == 0)
            goto INSN_18398A545
        endif

		INSN_18398A0EB:
		local26[7] = string10

		if (" packets" == 0)
            goto INSN_18398A12F
        endif

		if (" packets" == 0)
            goto INSN_18398A565
        endif

		INSN_18398A12F:
		local26[8] = " packets"

		System.String string11 = System.String.Concat(local26) //(String[] values)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string11) //(String value)

		System.String string12 = .ToString()

		System.String string13 = System.String.Concat("Storage allocated ", string12, " bytes") //(String str0, String str1, String str2)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string13) //(String value)
		Lidgren.Network.NetPeer m_peer2 = this.m_peer

		if (m_peer2.m_storagePool == 0)
            goto INSN_18398A356
        endif
		System.Int64 local46 = 5
		System.String[] local47 = new System.String[5]

		if ("Recycled pool " == 0)
            goto INSN_18398A1F5
        endif

		if ("Recycled pool " == 0)
            goto INSN_18398A585
        endif

		INSN_18398A1F5:
		local47[0] = "Recycled pool "
		Lidgren.Network.NetPeer m_peer3 = this.m_peer

		System.String string14 = .ToString()

		if (string14 == 0)
            goto INSN_18398A249
        endif

		if (string14 == 0)
            goto INSN_18398A5A5
        endif

		INSN_18398A249:
		local47[1] = string14

		if (" bytes (" == 0)
            goto INSN_18398A28D
        endif

		if (" bytes (" == 0)
            goto INSN_18398A5C5
        endif

		INSN_18398A28D:
		local47[2] = " bytes ("
		Lidgren.Network.NetPeer m_peer4 = this.m_peer

		System.String string15 = .ToString()

		if (string15 == 0)
            goto INSN_18398A2E1
        endif

		if (string15 == 0)
            goto INSN_18398A5E5
        endif

		INSN_18398A2E1:
		local47[3] = string15

		if (" entries)" == 0)
            goto INSN_18398A325
        endif

		if (" entries)" == 0)
            goto INSN_18398A605
        endif

		INSN_18398A325:
		local47[4] = " entries)"

		System.String string16 = System.String.Concat(local47) //(String[] values)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string16) //(String value)

		INSN_18398A356:

		System.String string17 = stringBuilder.ToString()
		return string17
		throw new System.NullReferenceException()

		INSN_18398A385:

		INSN_18398A3A5:

		INSN_18398A3C5:

		INSN_18398A3E5:

		INSN_18398A405:

		INSN_18398A425:

		INSN_18398A445:

		INSN_18398A465:

		INSN_18398A485:

		INSN_18398A4A5:

		INSN_18398A4C5:

		INSN_18398A4E5:

		INSN_18398A505:

		INSN_18398A525:

		INSN_18398A545:

		INSN_18398A565:

		INSN_18398A585:

		INSN_18398A5A5:

		INSN_18398A5C5:

		INSN_18398A5E5:

		INSN_18398A605:


