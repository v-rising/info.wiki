Type: NetPeer


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void HandleNatIntroduction(System.Int32 ptr)
		Lidgren.Network.NetIncomingMessage m_readHelperMessage = this.m_readHelperMessage
		m_readHelperMessage.m_bitLength = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = this.m_readHelperMessage
		m_readHelperMessage2.m_readPosition = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = this.m_readHelperMessage
		System.Int32 m_readPosition = m_readHelperMessage3.m_readPosition
		System.Byte[] m_data = m_readHelperMessage3.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		System.Net.IPEndPoint iPEndPoint = m_readHelperMessage3.ReadIPEndPoint()

		System.Net.IPEndPoint iPEndPoint2 = m_readHelperMessage3.ReadIPEndPoint()

		System.String string = m_readHelperMessage3.ReadString()

		if (byte == constant9)
		    Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		    Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		    if (m_disabledTypes == 1)
                goto INSN_1850C3669
            endif
		endif
        
		System.Int32 1 = 1

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = this.CreateMessage(1) //(Int32 initialCapacity)
		netOutgoingMessage.m_messageType = 138

		netOutgoingMessage.Write(byte) //(Byte source)

		netOutgoingMessage.Write(string) //(String source)

		System.Int32 int32 = System.Threading.Interlocked.Increment()
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = this.m_unsentUnconnectedMessages
		ulong local24 = 0

		..ctor(iPEndPoint, netOutgoingMessage) //(A item1, B item2)

		m_unsentUnconnectedMessages.Enqueue(local24) //(T item)
		System.Int32 1 = 1

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage2 = this.CreateMessage(1) //(Int32 initialCapacity)
		netOutgoingMessage2.m_messageType = 138

		netOutgoingMessage2.Write(byte) //(Byte source)

		netOutgoingMessage2.Write(string) //(String source)

		System.Int32 int322 = System.Threading.Interlocked.Increment()
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages2 = this.m_unsentUnconnectedMessages
		ulong local32 = 0

		..ctor(iPEndPoint2, netOutgoingMessage2) //(A item1, B item2)

		m_unsentUnconnectedMessages2.Enqueue(local32) //(T item)

		INSN_1850C3669:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void HandleNatPunch(System.Int32 ptr, System.Net.IPEndPoint senderEndPoint)
		Lidgren.Network.NetIncomingMessage m_readHelperMessage = this.m_readHelperMessage
		m_readHelperMessage.m_bitLength = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = this.m_readHelperMessage
		m_readHelperMessage2.m_readPosition = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = this.m_readHelperMessage
		System.Int32 m_readPosition = m_readHelperMessage3.m_readPosition
		System.Byte[] m_data = m_readHelperMessage3.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		System.String string = m_readHelperMessage3.ReadString()
		System.Int32 1 = 1

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = this.CreateMessage(1) //(Int32 initialCapacity)

		if (byte != constant10)
		    netOutgoingMessage.m_messageType = 142
		    ulong local15 = 0

		    netOutgoingMessage.Write(local15) //(Byte source)

		    netOutgoingMessage.Write(string) //(String source)

		    System.Int32 int32 = System.Threading.Interlocked.Increment()
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = this.m_unsentUnconnectedMessages
		    ulong local20 = 0

		    ..ctor(senderEndPoint, netOutgoingMessage) //(A item1, B item2)
		else
		    netOutgoingMessage.m_messageType = 143
		    System.Int64 local22 = 1

		    netOutgoingMessage.Write(local22) //(Byte source)

		    netOutgoingMessage.Write(string) //(String source)

		    System.Int32 int322 = System.Threading.Interlocked.Increment()
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages2 = this.m_unsentUnconnectedMessages
		    ulong local27 = 0

		    ..ctor(senderEndPoint, netOutgoingMessage) //(A item1, B item2)
		endif
        

		m_unsentUnconnectedMessages2.Enqueue(local27) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void HandleNatPunchConfirmRequest(System.Int32 ptr, System.Net.IPEndPoint senderEndPoint)
		Lidgren.Network.NetIncomingMessage m_readHelperMessage = this.m_readHelperMessage
		m_readHelperMessage.m_bitLength = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = this.m_readHelperMessage
		m_readHelperMessage2.m_readPosition = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = this.m_readHelperMessage
		System.Int32 m_readPosition = m_readHelperMessage3.m_readPosition
		System.Byte[] m_data = m_readHelperMessage3.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		System.String string = m_readHelperMessage3.ReadString()
		System.Int32 1 = 1

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = this.CreateMessage(1) //(Int32 initialCapacity)
		netOutgoingMessage.m_messageType = 143
		System.Boolean local14 = byte == constant11

		netOutgoingMessage.Write(local14) //(Byte source)

		netOutgoingMessage.Write(string) //(String source)

		System.Int32 int32 = System.Threading.Interlocked.Increment()
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = this.m_unsentUnconnectedMessages
		ulong local20 = 0

		..ctor(senderEndPoint, netOutgoingMessage) //(A item1, B item2)

		m_unsentUnconnectedMessages.Enqueue(local20) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void HandleNatPunchConfirmed(System.Int32 ptr, System.Net.IPEndPoint senderEndPoint)
		Lidgren.Network.NetIncomingMessage m_readHelperMessage = this.m_readHelperMessage
		m_readHelperMessage.m_bitLength = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = this.m_readHelperMessage
		m_readHelperMessage2.m_readPosition = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = this.m_readHelperMessage
		System.Int32 m_readPosition = m_readHelperMessage3.m_readPosition
		System.Byte[] m_data = m_readHelperMessage3.m_data
		System.Int32 8 = 8

		System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		if (byte != constant5)

		    System.String string = m_readHelperMessage3.ReadString()
		    System.Int32 10 = 10

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage()
		    netIncomingMessage.m_senderEndPoint = senderEndPoint

		    netIncomingMessage.Write(string) //(String source)

		    this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void DiscoverLocalPeers(System.Int32 serverPort, Lidgren.Network.NetOutgoingMessage um)

		if (um != 0)

		    if (um.m_isSent == False)
		    else
		        ulong local4 = 0

		        Lidgren.Network.NetOutgoingMessage netOutgoingMessage = this.CreateMessage(local4) //(Int32 initialCapacity)
		    endif
            
		    netOutgoingMessage.m_messageType = 136

		    System.Int32 int32 = System.Threading.Interlocked.Increment()
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = this.m_unsentUnconnectedMessages
		    ulong local9 = 0

		    System.Net.IPAddress broadcastAddress = Lidgren.Network.NetUtility.GetBroadcastAddress()
		    System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		    iPEndPoint..ctor(broadcastAddress, serverPort) //(IPAddress address, Int32 port)
		    ulong local13 = 0

		    ..ctor(iPEndPoint, netOutgoingMessage) //(A item1, B item2)

		    m_unsentUnconnectedMessages.Enqueue(local13) //(T item)
		    return
		    throw new System.NullReferenceException()
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Message has already been sent!") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Boolean DiscoverKnownPeer(System.Net.IPAddress ipAddress, System.Int32 serverPort, Lidgren.Network.NetOutgoingMessage om)
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor(ipAddress, serverPort) //(IPAddress address, Int32 port)

		if (om != 0)

		    if (om.m_isSent == False)
		    else
		        ulong local7 = 0

		        Lidgren.Network.NetOutgoingMessage netOutgoingMessage = this.CreateMessage(local7) //(Int32 initialCapacity)
		    endif
            
		    netOutgoingMessage.m_messageType = 136
		    netOutgoingMessage.m_recyclingCount = 1
		    ulong local9 = 0
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = this.m_unsentUnconnectedMessages

		    ..ctor(iPEndPoint, netOutgoingMessage) //(A item1, B item2)

		    m_unsentUnconnectedMessages.Enqueue(local9) //(T item)
		    return True
		    throw new System.NullReferenceException()
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Message has already been sent!") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void DiscoverKnownPeer(System.Net.IPEndPoint endPoint, Lidgren.Network.NetOutgoingMessage om)

		if (om != 0)

		    if (om.m_isSent == False)
		    else
		        ulong local4 = 0

		        Lidgren.Network.NetOutgoingMessage netOutgoingMessage = this.CreateMessage(local4) //(Int32 initialCapacity)
		    endif
            
		    netOutgoingMessage.m_messageType = 136
		    netOutgoingMessage.m_recyclingCount = 1
		    ulong local6 = 0
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = this.m_unsentUnconnectedMessages

		    ..ctor(endPoint, netOutgoingMessage) //(A item1, B item2)

		    m_unsentUnconnectedMessages.Enqueue(local6) //(T item)
		    return
		    throw new System.NullReferenceException()
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Message has already been sent!") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetSendResult SendFragmentedMessage(Lidgren.Network.NetOutgoingMessage msg, System.Collections.Generic.IList`1<Lidgren.Network.NetConnection> recipients, Lidgren.Network.NetDeliveryMethod method, System.Int32 sequenceChannel)
		. = 18446744073709551614
		ulong local5 = 0

		System.Int32 int32 = System.Threading.Interlocked.Increment()
		System.Int32 1 = 1
		this.m_lastUsedFragmentGroup = 1
		msg.m_fragmentGroup = 1
		System.Int32 m_bitLength = msg.m_bitLength
		m_bitLength += 7
		System.Int64 local11 = 0x7FFFFFFF

		if (IList`1 > 0)

		    if (local5 < local12)
		        local5 += local5

		        if (local5 == local12)
                    goto INSN_1850C7332
                endif
		        local5 += 1
		    endif
            
		    local5 += 1
		endif
        

		INSN_1850C7332:
		 += ICollection`1
		 += 312
		 += 
		System.Int64 local14 = 0x580

		System.Int32 fragmentationHeaderSize = Lidgren.Network.NetFragmentationHelper.GetFragmentationHeaderSize()
		local14 -= fragmentationHeaderSize
		fragmentationHeaderSize = m_bitLength
		System.Int32 local16 = fragmentationHeaderSize * local14
		System.Int32 local17 = fragmentationHeaderSize + 1
		if (local16 >= m_bitLength) local17 = fragmentationHeaderSize
		System.Int64 local18 = 4
		local18 += 1

		if (local8 >= 128)
            goto INSN_1850C73B0
        endif
		local18 += 1

		if (recipients >= 128)
            goto INSN_1850C73D0
        endif
		local18 += 1

		if (local14 >= 128)
            goto INSN_1850C73F0
        endif
		local18 += 1

		if (local17 >= 128)
            goto INSN_1850C7410
        endif
		local17 += local18

		if (local17 >= local14)
            goto INSN_1850C7383
        endif

		if (local5 >= local17)
            goto INSN_1850C764D
        endif
		ulong local21 = 0

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = .CreateMessage(local21) //(Int32 initialCapacity)
		netOutgoingMessage.m_bitLength = local8
		netOutgoingMessage.m_data = local21
		netOutgoingMessage.m_fragmentGroup = local8
		netOutgoingMessage.m_fragmentGroupTotalBits = m_bitLength
		netOutgoingMessage.m_fragmentChunkByteSize = local14
		netOutgoingMessage.m_fragmentChunkNumber = local5

		System.Int32 int322 = System.Threading.Interlocked.Add()

		if (int322 == 0)
            goto INSN_1850C75AA
        endif

		Lidgren.Network.NetSendResult netSendResult = int322.EnqueueMessage()
		System.Int32 local31 = netSendResult.value__

		if (netSendResult == 3)

		    System.Int32 int323 = System.Threading.Interlocked.Decrement()
		endif
        

		if (local31 > 1)
		endwhile
        
		goto INSN_1850C767A
        

		INSN_1850C75AA:
		local5 += 1

		if (int322 == 0)
            goto INSN_1850C7615
        endif

		INSN_1850C7615:

		if (local5 != 0)
            goto INSN_1850C7680
        endif

		if (local5 == 0)
            goto INSN_1850C763C
        endif
		System.Int32 -1 = 4294967295

		INSN_1850C763C:
		local5 += 1

		INSN_1850C764D:
		return local31
		throw new System.NullReferenceException()

		INSN_1850C7680:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void HandleReleasedFragment(Lidgren.Network.NetIncomingMessage im)
		ulong local2 = 0
		System.Byte[] m_data = im.m_data

		System.Int32 int32 = Lidgren.Network.NetFragmentationHelper.ReadHeader()

		System.Int32 int322 = Lidgren.Network.NetUtility.BytesToHoldBits()

		if (int322 < int322)
		    int322 += 1
		endif
        

		if ( >= int322)
            goto INSN_1850C3F3A
        endif
		System.Collections.Generic.Dictionary`2<Lidgren.Network.NetConnection,System.Collections.Generic.Dictionary`2<System.Int32,Lidgren.Network.ReceivedFragmentGroup>> m_receivedFragmentGroups = this.m_receivedFragmentGroups

		System.Boolean boolean = m_receivedFragmentGroups.TryGetValue()

		if (boolean != False)
            goto INSN_1850C3CBC
        endif
		System.Collections.Generic.Dictionary`2<System.Int32,Lidgren.Network.ReceivedFragmentGroup> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,Lidgren.Network.ReceivedFragmentGroup>()

		dictionary..ctor()
		System.Collections.Generic.Dictionary`2<Lidgren.Network.NetConnection,System.Collections.Generic.Dictionary`2<System.Int32,Lidgren.Network.ReceivedFragmentGroup>> m_receivedFragmentGroups2 = this.m_receivedFragmentGroups
		throw new System.NullReferenceException()

		INSN_1850C3CBC:

		System.Boolean boolean2 = m_receivedFragmentGroups2.TryGetValue()

		if (boolean2 != False)
            goto INSN_1850C3D8B
        endif
		Lidgren.Network.ReceivedFragmentGroup receivedFragmentGroup = new Lidgren.Network.ReceivedFragmentGroup()

		receivedFragmentGroup..ctor()
		System.Byte[] local17 = new System.Byte[int322]
		receivedFragmentGroup.Data = local17
		Lidgren.Network.NetBitVector netBitVector = new Lidgren.Network.NetBitVector()

		netBitVector..ctor()
		netBitVector. = netBitVector
		throw new System.NullReferenceException()

		INSN_1850C3D8B:
		System.String _message = local20._message
		System.Int64 local23 = 1

		_message.Set()
		System.Int32 m_bitLength = im.m_bitLength
		ulong local25 = 0
		m_bitLength += 7
		  = local23.
		System.Byte[] m_data2 = im.m_data
		m_bitLength -= netBitVector

		System.Buffer.BlockCopy()
		System.Int32[] m_data3 = netBitVector.m_data

		if ("{il2cpp array field local27->}" == m_bitLength)
            goto INSN_1850C3EF3
        endif

		if (this.m_incomingMessagesPool == local25)
            goto INSN_1850C3ECC
        endif
		System.Byte[] m_data4 = im.m_data
		im.m_data = local25

		this.Recycle(m_data4) //(Byte[] storage)
		im.m_readPosition = local25
		im.m_receivedMessageType = 128
		im.m_senderConnection = local25
		im.m_bitLength = local25
		im.m_isFragment = local25
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_incomingMessagesPool = this.m_incomingMessagesPool

		System.Int32 count = m_incomingMessagesPool.Count

		if (count >= this.m_maxCacheCount)
            goto INSN_1850C3ECC
        endif
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_incomingMessagesPool2 = this.m_incomingMessagesPool

		m_incomingMessagesPool2.Enqueue(im) //(T item)

		INSN_1850C3ECC:
		return

		INSN_1850C3EF3:
		System.Byte[] m_data5 = im.m_data
		im.m_data = m_data5
		im.m_bitLength = count
		im.m_isFragment = 0

		System.Boolean boolean3 = .Remove()

		this.ReleaseMessage(im) //(NetIncomingMessage msg)

		INSN_1850C3F3A:
		System.Int64 local38 = 5
		System.String[] local39 = new System.String[5]

		if ("Index out of bounds for chunk " == 0)
            goto INSN_1850C3F82
        endif

		if ("Index out of bounds for chunk " == 0)
            goto INSN_1850C40CE
        endif

		INSN_1850C3F82:
		local39[0] = "Index out of bounds for chunk "

		System.String string = .ToString()

		if (string == 0)
            goto INSN_1850C3FC6
        endif

		if (string == 0)
            goto INSN_1850C40EE
        endif

		INSN_1850C3FC6:
		local39[1] = string

		if (" (total chunks " == 0)
            goto INSN_1850C400A
        endif

		if (" (total chunks " == 0)
            goto INSN_1850C410E
        endif

		INSN_1850C400A:
		local39[2] = " (total chunks "

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_1850C404E
        endif

		if (string2 == 0)
            goto INSN_1850C412E
        endif

		INSN_1850C404E:
		local39[3] = string2

		if (")" == 0)
            goto INSN_1850C4092
        endif

		if (")" == 0)
            goto INSN_1850C414E
        endif

		INSN_1850C4092:
		local39[4] = ")"

		System.String string3 = System.String.Concat(local39) //(String[] values)

		this.LogWarning(string3) //(String message)
		throw new System.NullReferenceException()

		INSN_1850C40CE:

		INSN_1850C40EE:

		INSN_1850C410E:

		INSN_1850C412E:

		INSN_1850C414E:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Net.Sockets.Socket get_Socket()
		System.Net.Sockets.Socket m_socket = this.m_socket
		return m_socket



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void ReleaseMessage(Lidgren.Network.NetIncomingMessage msg)
		ulong local3 = 0

		if (msg.m_isFragment == local3)
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_releasedIncomingMessages = this.m_releasedIncomingMessages

		    m_releasedIncomingMessages.Enqueue(msg) //(T item)
		    System.Threading.AutoResetEvent m_messageReceivedEvent = this.m_messageReceivedEvent

		    if (m_messageReceivedEvent != 0)

		        System.Boolean boolean = m_messageReceivedEvent.Set()
		    endif
            
		    System.Collections.Generic.List`1<Lidgren.Network.NetTuple`2<System.Threading.SynchronizationContext,System.Threading.SendOrPostCallback>> m_receiveCallbacks = this.m_receiveCallbacks

		    if (m_receiveCallbacks == 0)
                goto INSN_1850C7152
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		    T current = enumerator.current

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1850C7115
            endif

		    [instruction error - managed method being called is null]

		    if (this == 0)
                goto INSN_1850C70DC
            endif

		    System.String string = this.ToString()

		    INSN_1850C70DC:
		    ulong local14 = 0

		    System.String string2 = System.String.Concat("Receive callback exception:", local14) //(String str0, String str1)

		    this.LogWarning(string2) //(String message)

		    INSN_1850C7115:

		    .Dispose()

		    if (local3 != 0)
                goto INSN_1850C716F
            endif
		else

		    this.HandleReleasedFragment(msg) //(NetIncomingMessage im)
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850C716F:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void BindSocket(System.Boolean reBind)
		. = 18446744073709551614
		ulong local2 = 0

		System.Double now = Lidgren.Network.NetTime.Now

		if (this.m_socket == 0)
		    Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		    System.Net.IPAddress m_localAddress = m_configuration.m_localAddress
		    System.Net.Sockets.AddressFamily m_Family = m_localAddress.m_Family
		    System.Net.Sockets.Socket socket = new System.Net.Sockets.Socket()
		    ulong local8 = 0
		    System.Int32 17 = 17
		    System.Int32 2 = 2
		    System.Int32 local9 = m_Family.value__

		    socket..ctor()
		    this.m_socket = socket
		else
		    ulong local10 = 0
		endif
        

		if (reBind == False)
            goto INSN_1850C14D7
        endif
		System.Net.Sockets.Socket m_socket = this.m_socket

		m_socket.SetSocketOption()

		INSN_1850C14D7:
		System.Net.Sockets.Socket m_socket2 = this.m_socket
		Lidgren.Network.NetPeerConfiguration m_configuration2 = this.m_configuration
		System.Int32 m_receiveBufferSize = m_configuration2.m_receiveBufferSize

		m_socket2.ReceiveBufferSize = m_receiveBufferSize
		System.Net.Sockets.Socket m_socket3 = this.m_socket
		Lidgren.Network.NetPeerConfiguration m_configuration3 = this.m_configuration
		System.Int32 m_sendBufferSize = m_configuration3.m_sendBufferSize

		m_socket3.SendBufferSize = m_sendBufferSize
		System.Net.Sockets.Socket m_socket4 = this.m_socket
		ulong local22 = 0

		m_socket4.Blocking = local22
		Lidgren.Network.NetPeerConfiguration m_configuration4 = this.m_configuration

		if (m_configuration4.m_dualStack == False)
            goto INSN_1850C1587
        endif
		System.Net.IPAddress m_localAddress2 = m_configuration4.m_localAddress

		if (m_localAddress2.IPv6Any != 23)
            goto INSN_1850C15A8
        endif
		System.Net.Sockets.Socket m_socket5 = this.m_socket

		m_socket5.DualMode = True

		INSN_1850C1587:
		Lidgren.Network.NetPeerConfiguration m_configuration5 = this.m_configuration
		System.Net.IPAddress m_localAddress3 = m_configuration5.m_localAddress

		if (reBind == False)
            goto INSN_1850C15BC
        endif

		INSN_1850C15A8:

		this.LogWarning("Configuration specifies Dual Stack but does not use IPv6 local address; Dual stack will not work.") //(String message)

		INSN_1850C15BC:
		System.Int32 m_port = m_configuration5.m_port
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor(m_localAddress3, m_port) //(IPAddress address, Int32 port)
		System.Net.Sockets.Socket m_socket6 = this.m_socket

		m_socket6.Bind(iPEndPoint) //(EndPoint localEP)
		System.Net.Sockets.Socket m_socket7 = this.m_socket
		System.Byte[] local37 = new System.Byte[1]
		ulong local39 = 0

		System.Boolean boolean = System.Convert.ToBoolean(local39) //(SByte value)
		local37[0] = boolean

		System.Int32 int32 = m_socket7.IOControl()
		ulong local44 = 0

		System.Net.EndPoint localEndPoint = m_socket7.LocalEndPoint
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local46 = 0
		  = localEndPoint.
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void InitializeNetwork()
		ulong local2 = 0
		System.Object m_initializeLock = this.m_initializeLock

		System.Threading.Monitor.Enter(m_initializeLock, local2) //(Object obj, Boolean& lockTaken)
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		m_configuration.m_isLocked = True

		if (this.m_status != 2)
		    Lidgren.Network.NetPeerConfiguration m_configuration2 = this.m_configuration

		    if (m_configuration2.m_enableUPnP != local2)
		        Lidgren.Network.NetUPnP netUPnP = new Lidgren.Network.NetUPnP()

		        netUPnP..ctor(this) //(NetPeer peer)
		        this.m_upnp = netUPnP
		    endif
            
		    this.m_storageSlotsUsedCount = local2
		    Lidgren.Network.NetPeerConfiguration m_configuration3 = this.m_configuration

		    if (m_configuration3.m_useMessageRecycling != False)
                goto INSN_1850C4A19
            endif
		    this.m_storagePool = local2
		    this.m_outgoingMessagesPool = local2
		    this.m_incomingMessagesPool = local2

		    INSN_1850C4A19:
		    System.Collections.Generic.List`1<System.Byte[]> list = new System.Collections.Generic.List`1<System.Byte[]>()
		    System.Int64 local14 = 16

		    list..ctor(local14) //(Int32 capacity)
		    this.m_storagePool = list
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> netQueue = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage>()
		    System.Int64 local16 = 4

		    netQueue..ctor(local16) //(Int32 initialCapacity)
		    this.m_outgoingMessagesPool = netQueue
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> netQueue2 = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage>()
		    System.Int64 local18 = 4

		    netQueue2..ctor(local18) //(Int32 initialCapacity)
		    this.m_incomingMessagesPool = netQueue2
		    Lidgren.Network.NetPeerConfiguration m_configuration4 = this.m_configuration
		    System.Int32 m_recycledCacheMaxCount = m_configuration4.m_recycledCacheMaxCount
		    this.m_maxCacheCount = m_recycledCacheMaxCount
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_releasedIncomingMessages = this.m_releasedIncomingMessages

		    m_releasedIncomingMessages.Clear()
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = this.m_unsentUnconnectedMessages

		    m_unsentUnconnectedMessages.Clear()
		    System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes = this.m_handshakes

		    m_handshakes.Clear()
		    ulong local25 = 0

		    this.BindSocket(local25) //(Boolean reBind)
		    Lidgren.Network.NetPeerConfiguration m_configuration5 = this.m_configuration
		    System.Int32 m_receiveBufferSize = m_configuration5.m_receiveBufferSize
		    System.Byte[] local28 = new System.Byte[m_receiveBufferSize]
		    this.m_receiveBuffer = local28
		    Lidgren.Network.NetPeerConfiguration m_configuration6 = this.m_configuration
		    System.Int32 m_sendBufferSize = m_configuration6.m_sendBufferSize
		    System.Byte[] local31 = new System.Byte[m_sendBufferSize]
		    this.m_sendBuffer = local31
		    Lidgren.Network.NetIncomingMessage netIncomingMessage = new Lidgren.Network.NetIncomingMessage()

		    netIncomingMessage..ctor()
		    netIncomingMessage.m_incomingMessageType = local2
		    this.m_readHelperMessage = netIncomingMessage
		    Lidgren.Network.NetIncomingMessage m_readHelperMessage = this.m_readHelperMessage
		    System.Byte[] m_receiveBuffer = this.m_receiveBuffer
		    m_readHelperMessage.m_data = m_receiveBuffer
		    ulong local36 = 0

		    System.Byte[] macAddressBytes = Lidgren.Network.NetUtility.GetMacAddressBytes()
		    System.Net.Sockets.Socket m_socket = this.m_socket
		    ulong local39 = 0

		    System.Net.EndPoint localEndPoint = m_socket.LocalEndPoint
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != IPEndPoint)
                goto INSN_1850C4C8F
            endif

		    INSN_1850C4C8F:
		    ulong local42 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != IPEndPoint)
                goto INSN_1850C4CBC
            endif

		    INSN_1850C4CBC:
		    ulong local44 = 0

		    System.Int32 hashCode = localEndPoint.GetHashCode()

		    System.Byte[] bytes = System.BitConverter.GetBytes(hashCode) //(Int32 value)
		    System.Int32 length = bytes.Length
		    System.Byte[] local49 = new System.Byte[length]
		    System.Int32 length2 = bytes.Length
		    ulong local51 = 0
		    ulong local52 = 0

		    System.Array.Copy(bytes, local52, local49, local51, length2) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		    System.Int32 length3 = macAddressBytes.Length
		    System.Int32 length4 = bytes.Length
		    ulong local55 = 0

		    System.Array.Copy(macAddressBytes, local55, local49, length4, length3) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)

		    System.Byte[] byteArray = Lidgren.Network.NetUtility.ComputeSHAHash(local49) //(Byte[] bytes)
		    ulong local59 = 0

		    System.Int64 int64 = System.BitConverter.ToInt64(byteArray, local59) //(Byte[] value, Int32 startIndex)
		    this.m_uniqueIdentifier = int64
		    this.m_status = 2
		else
		endif
        

		if ( == 0)
            goto INSN_1850C4DAF
        endif

		System.Threading.Monitor.Exit(m_initializeLock) //(Object obj)

		INSN_1850C4DAF:

		if (constant87 != 0)
            goto INSN_1850C4E0E
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850C4E0E:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void NetworkLoop()

		this.Heartbeat()

		System.String string = this.ToString()

		.LogWarning(string) //(String message)

		.ExecutePeerShutdown()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void ExecutePeerShutdown()
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes = this.m_handshakes

		System.Int32 count = m_handshakes.Count
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = this.m_connections
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> list = new System.Collections.Generic.List`1<Lidgren.Network.NetConnection>()

		list..ctor()
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections2 = this.m_connections

		System.Threading.Monitor.Enter()
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections3 = this.m_connections

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local3 != 0)

		        list.Add(local3) //(T item)
		    endif
            
		    local4 += 1

		    .Dispose()

		    if (local4 != 0)
                goto INSN_1850C2D68
            endif

		    if (local4 == 0)
                goto INSN_1850C2875
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 116)
                goto INSN_1850C2875
            endif

		    INSN_1850C2875:

		    if ( == 0)
                goto INSN_1850C28AD
            endif

		    System.Threading.Monitor.Exit(m_connections2) //(Object obj)

		    INSN_1850C28AD:

		    if (local4 != 0)
                goto INSN_1850C2D78
            endif

		    if (local4 == 0)
                goto INSN_1850C28D0
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1850C28D0:

		    System.Threading.Monitor.Enter()

		    System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = .Values

		    System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1850C29A8
            endif

		    if (local3 == 0)
                goto INSN_1850C2950
            endif

		    System.Boolean boolean3 = list.Contains(local3) //(T item)

		    if (boolean3 != False)
                goto INSN_1850C2950
            endif

		    list.Add(local3) //(T item)

		    INSN_1850C29A8:
		    local20 += 1

		    .Dispose()

		    if (local4 != 0)
                goto INSN_1850C2D89
            endif

		    if (local20 == 0)
                goto INSN_1850C2A13
            endif
		    System.Int32 local30 = local20 - 1

		    if ( != 222)
                goto INSN_1850C2A13
            endif

		    INSN_1850C2A13:

		    if ( == 0)
                goto INSN_1850C2A4A
            endif

		    System.Threading.Monitor.Exit(m_connections2) //(Object obj)

		    INSN_1850C2A4A:

		    if (local4 != 0)
                goto INSN_1850C2D9E
            endif

		    if (local20 == 0)
                goto INSN_1850C2A6C
            endif
		    System.Int32 local33 = local20 - 1
		    local30 = local33

		    INSN_1850C2A6C:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_1850C2AD7
            endif

		    local3.ExecuteDisconnect()

		    INSN_1850C2AD7:
		    local33 += 1

		    .Dispose()

		    if (local4 != 0)
                goto INSN_1850C2DAF
            endif

		    if (local33 == 0)
                goto INSN_1850C2B38
            endif
		    System.Int32 local40 = local33 - 1
		    local33 = local40
		    if ( == 274) local33 = local40

		    INSN_1850C2B38:

		    .Heartbeat()
		    System.Int32 10 = 10

		    Lidgren.Network.NetUtility.Sleep(10) //(Int32 milliseconds)

		    System.Threading.Monitor.Enter()
		    local33 += 1
		    ulong local48 = 0

		    .Shutdown(local48) //(SocketShutdown how)
		    System.Int32 2 = 2

		    .Close(2) //(Int32 timeout)
		    local33 += 1
		    local33 += 1
		    ulong local53 = 0

		    if (10 == 0)
                goto INSN_1850C2C63
            endif

		    System.Boolean boolean5 = .Set()

		    INSN_1850C2C63:

		    if (local4 != 0)
                goto INSN_1850C2DC6
            endif

		    if (local33 == 0)
                goto INSN_1850C2C81
            endif
		    System.Int32 local57 = local33 - 1
		    if ( == 392) local33 = local57

		    INSN_1850C2C81:
		    local57.m_value = local53
		    local57.m_value = local53

		    local57.Clear()

		    local57.Clear()

		    local57.Clear()

		    local57.Clear()

		    if ( == 0)
                goto INSN_1850C2D46
            endif

		    System.Threading.Monitor.Exit(local43) //(Object obj)

		    INSN_1850C2D46:

		    if (local4 != 0)
                goto INSN_1850C2DE5
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_1850C2D68:
		    throw new System.NullReferenceException()

		    INSN_1850C2D78:
		    throw new System.NullReferenceException()

		    INSN_1850C2D89:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1850C2D9E:
		    throw new System.NullReferenceException()

		    INSN_1850C2DAF:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1850C2DC6:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1850C2DE5:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void Heartbeat()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = this.m_connections
		System.Int64 local7 = 0x4E2
		System.Int64 local8 = 250

		if (local7 <= local8)

		    if (local7 <= local8)
                goto INSN_1850C46A3
            endif
		endif
        
		System.UInt32 m_frameCounter = this.m_frameCounter
		m_frameCounter += 1
		this.m_frameCounter = m_frameCounter
		System.Int64 local11 = 0xAAAAAAAB

		if (m_frameCounter != local11)
            goto INSN_1850C4490
        endif
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes = this.m_handshakes

		System.Int32 count = m_handshakes.Count
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes2 = this.m_handshakes

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1850C4430
        endif

		local2.UnconnectedHeartbeat(now) //(Double now)
		  = local2.

		if (boolean == True)
            goto INSN_1850C4430
        endif

		if (boolean == True)
            goto INSN_1850C441C
        endif
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes3 = this.m_handshakes

		System.Int32 count2 = m_handshakes3.Count

		if (count2 == count)
            goto INSN_1850C43A0
        endif
		local3 += 1

		INSN_1850C441C:
		local3 += 1

		INSN_1850C4430:
		local3 += 1

		.Dispose()

		if (constant35 != 0)
            goto INSN_1850C47EF
        endif

		if (local3 == 0)
            goto INSN_1850C4490
        endif
		System.Int32 -1 = 4294967295

		INSN_1850C4490:
		. = 1
		. = 0
		ulong local27 = 0

		System.Threading.Monitor.Enter()
		ulong local28 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = count.

		count.Heartbeat(now, local27) //(Double now, UInt32 frameCounter)

		if ( != 7)
            goto INSN_1850C44F7
        endif

		count.RemoveAt(local2) //(Int32 index)
		  = count.

		System.Boolean boolean2 = count.Remove(local2) //(TKey key)
		ulong local32 = 0

		if ( == 0)
            goto INSN_1850C45D2
        endif

		System.Threading.Monitor.Exit()

		INSN_1850C45D2:

		if (constant59 != 0)
            goto INSN_1850C4820
        endif
		. = 0

		System.Boolean boolean3 = .TryDequeue(local2) //(T& item)

		if (boolean3 == False)
            goto INSN_1850C46A3
        endif

		System.Int32 int32 = local2.Encode()
		count = int32
		System.Int32 36 = 36

		System.Int32 int322 = System.Threading.Interlocked.Decrement()

		.Recycle(local2) //(NetOutgoingMessage msg)

		.SendPacket()

		INSN_1850C46A3:

		if (constant57 == 0)
            goto INSN_1850C46B3
        endif

		.CheckForDiscoveryTimeout()

		INSN_1850C46B3:

		if (constant57 == 0)
            goto INSN_1850C476F
        endif
		ulong local45 = 0
		System.Int64 local46 = 1000

		System.Boolean boolean4 = .Poll(local46, local45) //(Int32 microSeconds, SelectMode mode)

		if (boolean4 == False)
            goto INSN_1850C476F
        endif
		ulong local48 = 0

		System.Double now2 = Lidgren.Network.NetTime.Now
		now = now2

		.ReceiveSocketData(now) //(Double now)

		System.Int32 available = .Available

		[instruction error - managed method being called is null]

		if (local3 != 0x2746)
            goto INSN_1850C478A
        endif

		.LogWarning("ConnectionReset") //(String message)

		INSN_1850C476F:
		return

		INSN_1850C478A:

		if ("ConnectionReset" != 0x2749)
            goto INSN_1850C47A5
        endif
		System.Int64 local56 = 1

		.BindSocket(local56) //(Boolean reBind)

		INSN_1850C47A5:

		System.String string = local2.ToString()

		System.String string2 = System.String.Concat("Socket exception: ", string) //(String str0, String str1)
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850C47EF:

		INSN_1850C4820:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void ReceiveSocketData(System.Double now)
		. = 18446744073709551614
		ulong local2 = 0
		System.Net.Sockets.Socket m_socket = this.m_socket
		System.Byte[] m_receiveBuffer = this.m_receiveBuffer
		System.Int32 length = m_receiveBuffer.Length
		ulong local7 = 0

		System.Int32 int32 = m_socket.ReceiveFrom()

		if (local7 == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local10 = 0

		    if (local7 == 0)
                goto INSN_1850C5ECE
            endif
		endif
        
		Lidgren.Network.NetUPnP m_upnp = this.m_upnp

		if (m_upnp == 0)
            goto INSN_1850C56C8
        endif

		if (m_upnp <= 0)
            goto INSN_1850C56C8
        endif

		if (int32 <= 32)
            goto INSN_1850C56C8
        endif
		ulong local12 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		System.Boolean boolean = uTF8.Contains("upnp:rootdevice") //(String value)

		if (boolean != False)
            goto INSN_1850C561E
        endif

		System.Boolean boolean2 = uTF8.Contains("UPnP/1.0") //(String value)

		if (boolean2 == False)
            goto INSN_1850C56C8
        endif

		INSN_1850C561E:

		System.String string = uTF8.ToLower()

		System.Int32 int322 = string.IndexOf("location:") //(String value)

		System.String string2 = uTF8.Substring()

		System.Int32 int323 = string2.IndexOf("") //(String value)
		ulong local30 = 0

		System.String string3 = string2.Substring(local30, int323) //(Int32 startIndex, Int32 length)

		System.String string4 = string3.Trim()
		Lidgren.Network.NetUPnP m_upnp2 = this.m_upnp

		m_upnp2.ExtractServiceUrl(string4) //(String resp)
		return

		INSN_1850C56C8:
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_connectionLookup = this.m_connectionLookup

		System.Boolean boolean3 = m_connectionLookup.TryGetValue(local7, local2) //(TKey key, TValue& value)
		int32 -= local2
		local2 += 1
		System.Byte[] m_receiveBuffer2 = this.m_receiveBuffer
		System.Byte local39 = m_receiveBuffer2[local2]
		System.Int32 1 = 1
		System.Int32 length2 = m_receiveBuffer2.Length
		System.Byte byte = m_receiveBuffer2[]
		local2 += 2
		System.Byte local42 = m_receiveBuffer2[local2]
		local42 = byte
		System.Int32 1 = 1
		local2 += 3
		System.Byte byte2 = m_receiveBuffer2[local2]
		System.Int32 4 = 4
		System.Byte local44 = m_receiveBuffer2[]

		System.Int32 int324 = Lidgren.Network.NetUtility.BytesToHoldBits(local44) //(Int32 numBits)
		int32 -= local2

		if (local39 <= constant61)
            goto INSN_1850C5AB0
        endif

		if (local39 >= constant62)
            goto INSN_1850C596A
        endif

		if ( != 0)
            goto INSN_1850C5873
        endif
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration

		if (m_configuration != 0)
            goto INSN_1850C5873
        endif

		INSN_1850C5873:
		System.Int32 8 = 8

		Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage(8, int324) //(NetIncomingMessageType tp, Int32 minimumByteSize)
		netIncomingMessage.m_isFragment = local42
		netIncomingMessage.m_sequenceNumber = local42
		netIncomingMessage.m_receivedMessageType = local39
		netIncomingMessage.m_senderConnection = local2
		netIncomingMessage.m_senderEndPoint = local7
		netIncomingMessage.m_bitLength = local44
		ulong local51 = 0
		System.Byte[] m_data = netIncomingMessage.m_data
		System.Byte[] m_receiveBuffer3 = this.m_receiveBuffer

		System.Buffer.BlockCopy(m_receiveBuffer3, local2, m_data, local51, int324) //(Array src, Int32 srcOffset, Array dst, Int32 dstOffset, Int32 count)

		if (local2 != 0)
            goto INSN_1850C5924
        endif
		netIncomingMessage.m_incomingMessageType = 2

		this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)

		INSN_1850C5924:
		  = local2.

		if ( == 0)
            goto INSN_1850C590A
        endif

		local2.ReceivedMessage(netIncomingMessage) //(NetIncomingMessage msg)

		INSN_1850C596A:

		if (local2 != 0)
            goto INSN_1850C5999
        endif

		this.ReceivedUnconnectedLibraryMessage()

		INSN_1850C5999:

		this.ReceivedLibraryMessage()

		[instruction error - managed method being called is null]

		if (local7 == 0)
            goto INSN_1850C5A45
        endif

		System.String string5 = local7.ToString()

		INSN_1850C5A45:
		ulong local59 = 0

		System.String string6 = System.String.Concat()

		this.LogError(string6) //(String message)

		INSN_1850C5AB0:

		System.String string7 = string6.ToString()
		local63 = string6

		System.String string8 = System.String.Concat("Unexpected NetMessageType: ", string7) //(String str0, String str1)

		[instruction error - managed method being called is null]
		System.Int64 local67 = 8
		System.String[] local68 = new System.String[8]
		local68[0] = "Malformed packet; stated payload length "

		System.String string9 = .ToString()
		local68[1] = string9
		local68[2] = ", remaining bytes "

		System.String string10 = .ToString()
		local68[3] = string10
		local68[4] = ", ip "

		if (local7 == 0)
            goto INSN_1850C5C45
        endif

		System.String string11 = local7.ToString()

		INSN_1850C5C45:
		throw new System.IndexOutOfRangeException()
		local68[6] = ", tp: "

		System.String string12 = local75.ToString()
		local77 = local75
		local68[7] = string12

		System.String string13 = System.String.Concat(local68) //(String[] values)

		this.LogWarning(string13) //(String message)
		  = string12.

		if (local2 == 0)
            goto INSN_1850C56AD
        endif
		  = local2.
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void FlushSendQueue()
		this.m_executeFlushSendQueue = True
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void HandleIncomingDiscoveryRequest(System.Double now, System.Net.IPEndPoint senderEndPoint, System.Int32 ptr, System.Int32 payloadByteLength)
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		if (m_disabledTypes != 1)
		    System.Int32 32 = 32

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage()

		    if (constant3 > 0)
		        System.Byte[] m_receiveBuffer = this.m_receiveBuffer

		        System.Buffer.BlockCopy()
		    endif
            
		    netIncomingMessage.m_senderEndPoint = senderEndPoint
		    netIncomingMessage.m_bitLength = netIncomingMessage

		    this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void HandleIncomingDiscoveryResponse(System.Double now, System.Net.IPEndPoint senderEndPoint, System.Int32 ptr, System.Int32 payloadByteLength)
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		if (m_disabledTypes != 1)
		    System.Int32 64 = 64

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage()

		    if (constant3 > 0)
		        System.Byte[] m_receiveBuffer = this.m_receiveBuffer

		        System.Buffer.BlockCopy()
		    endif
            
		    netIncomingMessage.m_senderEndPoint = senderEndPoint
		    netIncomingMessage.m_bitLength = netIncomingMessage

		    this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void ReceivedUnconnectedLibraryMessage(System.Double now, System.Net.IPEndPoint senderEndPoint, Lidgren.Network.NetMessageType tp, System.Int32 ptr, System.Int32 payloadByteLength)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes = this.m_handshakes

		System.Boolean boolean = m_handshakes.TryGetValue(senderEndPoint, local6) //(TKey key, TValue& value)

		if (boolean == False)
		     += 4294967165

		    if (constant25 <= 12)
		        m_handshakes += constant27
		        Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration

		        if (m_configuration.m_acceptIncomingConnections != local6)
		            System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes2 = this.m_handshakes

		            System.Int32 count = m_handshakes2.Count
		            System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = this.m_connections
		            Lidgren.Network.NetPeerConfiguration m_configuration2 = this.m_configuration
		            System.Int32 _size = m_connections._size
		            count += _size

		            if (count < m_configuration2.m_maximumConnections)
		                Lidgren.Network.NetConnection netConnection = new Lidgren.Network.NetConnection()

		                netConnection..ctor(this, senderEndPoint) //(NetPeer peer, IPEndPoint remoteEndPoint)
		                netConnection.m_status = 2
		                System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes3 = this.m_handshakes
		                throw new System.NullReferenceException()

		                netConnection.ReceivedHandshake()
		                return
		            endif
                    
		            ulong local21 = 0

		            [instruction error - managed method being called is null]

		            if (count != 0)
                        goto INSN_1850C61B7
                    endif
		            local21 += 2

		            INSN_1850C61B7:
		            System.Int64 local22 = 1

		            Lidgren.Network.NetOutgoingMessage netOutgoingMessage = this.CreateMessage(local22) //(Int32 initialCapacity)

		            netOutgoingMessage.Write("Server full") //(String source)
		            netOutgoingMessage.m_messageType = 135

		            this.SendLibrary(netOutgoingMessage, senderEndPoint) //(NetOutgoingMessage msg, IPEndPoint recipient)
		        endif
                

		        this.LogWarning("Received Connect, but we're not accepting incoming connections!") //(String message)
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes4 = this.m_handshakes

		        System.Threading.Monitor.Enter(m_handshakes4, local6) //(Object obj, Boolean& lockTaken)
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes5 = this.m_handshakes

		        System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		        System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_1850C63CD
                endif
		          = boolean2.

		        if (boolean2 == False)
                    goto INSN_1850C6280
                endif
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_connectionLookup = this.m_connectionLookup

		        System.Boolean boolean3 = m_connectionLookup.Remove()
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes6 = this.m_handshakes

		        System.Boolean boolean4 = m_handshakes6.Remove()
		        m_handshakes6. = senderEndPoint
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_connectionLookup2 = this.m_connectionLookup
		        throw new System.NullReferenceException()
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes7 = this.m_handshakes
		        throw new System.NullReferenceException()

		        .ReceivedHandshake()
		        local6 += 1

		        INSN_1850C63CD:
		        local6 += 1

		        .Dispose()

		        if (current != 0)
                    goto INSN_1850C6978
                endif

		        if (local6 == 0)
                    goto INSN_1850C643C
                endif
		        System.Int32 -1 = 4294967295

		        if (-1 != 691)
                    goto INSN_1850C6433
                endif

		        INSN_1850C6433:

		        if (-1 != 457)
                    goto INSN_1850C643C
                endif

		        INSN_1850C643C:
		        ulong local48 = 0

		        if ( == 0)
                    goto INSN_1850C6470
                endif

		        System.Threading.Monitor.Exit(m_handshakes4) //(Object obj)

		        INSN_1850C6470:

		        if (current != 0)
                    goto INSN_1850C6988
                endif

		        if (local6 == 0)
                    goto INSN_1850C6491
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 691)

		            INSN_1850C6491:

		            if (constant79 == 0)
                        goto INSN_1850C6503
                    endif

		            INSN_1850C6503:

		            System.String string = System.String.Concat()

		            this.LogWarning(string) //(String message)

		            this.HandleIncomingDiscoveryRequest()

		            this.HandleIncomingDiscoveryResponse()
		            Lidgren.Network.NetPeerConfiguration m_configuration3 = this.m_configuration
		            Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration3.m_disabledTypes

		            if (m_disabledTypes != 1)

		                this.HandleNatPunch()
		                Lidgren.Network.NetPeerConfiguration m_configuration4 = this.m_configuration
		                Lidgren.Network.NetIncomingMessageType m_disabledTypes2 = m_configuration4.m_disabledTypes

		                if (m_disabledTypes2 != 1)

		                    this.HandleNatIntroduction(-1) //(Int32 ptr)
		                    Lidgren.Network.NetPeerConfiguration m_configuration5 = this.m_configuration
		                    Lidgren.Network.NetIncomingMessageType m_disabledTypes3 = m_configuration5.m_disabledTypes

		                    if (m_disabledTypes3 != 1)
		                        Lidgren.Network.NetIncomingMessage m_readHelperMessage = this.m_readHelperMessage
		                        m_readHelperMessage.m_bitLength = m_disabledTypes3
		                        Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = this.m_readHelperMessage
		                        m_readHelperMessage2.m_readPosition = m_disabledTypes3
		                        Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = this.m_readHelperMessage
		                        System.Int32 m_readPosition = m_readHelperMessage3.m_readPosition
		                        System.Int32 8 = 8
		                        System.Byte[] m_data = m_readHelperMessage3.m_data

		                        System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte(m_data, 8, m_readPosition) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		                        System.String string2 = m_readHelperMessage3.ReadString()
		                        System.Int32 1 = 1

		                        Lidgren.Network.NetOutgoingMessage netOutgoingMessage2 = this.CreateMessage(1) //(Int32 initialCapacity)
		                        netOutgoingMessage2.m_messageType = 143
		                        System.Boolean local74 = byte == constant109

		                        netOutgoingMessage2.Write(local74) //(Byte source)

		                        netOutgoingMessage2.Write(string2) //(String source)

		                        System.Int32 int32 = System.Threading.Interlocked.Increment()
		                        Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> m_unsentUnconnectedMessages = this.m_unsentUnconnectedMessages
		                        ulong local80 = 0

		                        ..ctor()

		                        m_unsentUnconnectedMessages.Enqueue(local80) //(T item)
		                          = m_unsentUnconnectedMessages.
		                          = local80.

		                        if (local80 != 1)
		                              = m_unsentUnconnectedMessages.
		                            m_unsentUnconnectedMessages.m_lock = local80
		                              = m_unsentUnconnectedMessages.
		                            m_unsentUnconnectedMessages. = local80
		                              = m_unsentUnconnectedMessages.
		                            System.Int32 m_readPosition2 = netOutgoingMessage2.m_readPosition
		                            System.Int32 8 = 8
		                            System.Byte[] m_data2 = netOutgoingMessage2.m_data

		                            System.Byte byte2 = Lidgren.Network.NetBitWriter.ReadByte(m_data2, 8, m_readPosition2) //(Byte[] fromBuffer, Int32 numberOfBits, Int32 readBitOffset)

		                            if (byte2 != constant122)

		                                System.String string3 = netOutgoingMessage2.ReadString()
		                                System.Int32 10 = 10

		                                Lidgren.Network.NetIncomingMessage netIncomingMessage = m_unsentUnconnectedMessages.CreateIncomingMessage()
		                                netIncomingMessage.m_senderEndPoint = 0

		                                netIncomingMessage.Write(string3) //(String source)

		                                m_unsentUnconnectedMessages.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		                            endif
                                    

		                            if (senderEndPoint == 0)
                                        goto INSN_1850C6887
                                    endif

		                            System.String string4 = senderEndPoint.ToString()

		                            INSN_1850C6887:

		                            System.String string5 = System.String.Concat()
		                            Lidgren.Network.NetPeerConfiguration m_configuration6 = this.m_configuration
		                            Lidgren.Network.NetIncomingMessageType m_disabledTypes4 = m_configuration6.m_disabledTypes

		                            if (m_disabledTypes4 != 1)

		                                Lidgren.Network.NetIncomingMessage netIncomingMessage2 = this.CreateIncomingMessage()

		                                this.ReleaseMessage(netIncomingMessage2) //(NetIncomingMessage msg)
		                            endif
                                    
		                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void AcceptConnection(Lidgren.Network.NetConnection conn)
		ulong local4 = 0
		ulong local5 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		Lidgren.Network.NetPeerConfiguration m_peerConfiguration = conn.m_peerConfiguration
		conn.m_largestSuccessfulMTU = 512
		conn.m_smallestFailedMTU = 4294967295
		System.Int32 m_maximumTransmissionUnit = m_peerConfiguration.m_maximumTransmissionUnit
		conn.m_currentMTU = m_maximumTransmissionUnit
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes = this.m_handshakes
		System.Net.IPEndPoint m_remoteEndPoint = conn.m_remoteEndPoint

		System.Boolean boolean = m_handshakes.Remove(m_remoteEndPoint) //(TKey key)

		if (boolean == False)
		    Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration

		    if (m_configuration != 0)

		        Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage(512, "AcceptConnection called but m_handshakes did not contain it!") //(NetIncomingMessageType tp, String text)

		        this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		    endif
            
		    System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = this.m_connections

		    System.Threading.Monitor.Enter()
		    System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections2 = this.m_connections

		    System.Boolean boolean2 = m_connections2.Contains(conn) //(T item)

		    if (boolean2 != False)
                goto INSN_1850C12D1
            endif
		    System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections3 = this.m_connections

		    m_connections3.Add(conn) //(T item)
		    System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_connectionLookup = this.m_connectionLookup
		    throw new System.NullReferenceException()

		    INSN_1850C12D1:
		    Lidgren.Network.NetPeerConfiguration m_configuration2 = this.m_configuration

		    if (m_configuration2 == 0)
                goto INSN_1850C130F
            endif

		    Lidgren.Network.NetIncomingMessage netIncomingMessage2 = this.CreateIncomingMessage(512, "AcceptConnection called but m_connection already contains it!") //(NetIncomingMessageType tp, String text)

		    this.ReleaseMessage(netIncomingMessage2) //(NetIncomingMessage msg)

		    INSN_1850C130F:

		    if ( == 0)
                goto INSN_1850C132C
            endif

		    System.Threading.Monitor.Exit(m_connections) //(Object obj)

		    INSN_1850C132C:

		    if (constant33 != 0)
                goto INSN_1850C135B
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1850C135B:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetIncomingMessage SetupReadHelperMessage(System.Int32 ptr, System.Int32 payloadLength)
		Lidgren.Network.NetIncomingMessage m_readHelperMessage = this.m_readHelperMessage
		m_readHelperMessage.m_bitLength = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage2 = this.m_readHelperMessage
		m_readHelperMessage2.m_readPosition = 
		Lidgren.Network.NetIncomingMessage m_readHelperMessage3 = this.m_readHelperMessage
		return m_readHelperMessage3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Boolean SendMTUPacket(System.Int32 numBytes, System.Net.IPEndPoint target)
		. = 18446744073709551614
		ulong local3 = 0
		System.Net.Sockets.Socket m_socket = this.m_socket

		m_socket.DontFragment = True
		System.Net.Sockets.Socket m_socket2 = this.m_socket

		System.Int32 int32 = m_socket2.SendTo()

		if ( != int32)
		    System.Int32 5 = 5
		    System.String[] local10 = new System.String[0]

		    if ("Failed to send the full " != 0)

		        if ("Failed to send the full " == 0)
                    goto INSN_1850C7C92
                endif
		    endif
            
		    local10[0] = "Failed to send the full "

		    System.String string = .ToString()

		    if (string == 0)
                goto INSN_1850C78A3
            endif

		    if (string == 0)
                goto INSN_1850C7CB1
            endif

		    INSN_1850C78A3:
		    local10[1] = string

		    if ("; only " == 0)
                goto INSN_1850C78E7
            endif

		    if ("; only " == 0)
                goto INSN_1850C7CCF
            endif

		    INSN_1850C78E7:
		    local10[2] = "; only "

		    System.String string2 = .ToString()

		    if (string2 == 0)
                goto INSN_1850C792C
            endif

		    if (string2 == 0)
                goto INSN_1850C7CED
            endif

		    INSN_1850C792C:
		    local10[3] = string2

		    if (" bytes sent in packet!" == 0)
                goto INSN_1850C7970
            endif

		    if (" bytes sent in packet!" == 0)
                goto INSN_1850C7D0B
            endif

		    INSN_1850C7970:
		    local10[4] = " bytes sent in packet!"

		    System.String string3 = System.String.Concat(local10) //(String[] values)
		    Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration

		    if (m_configuration == 0)
                goto INSN_1850C79D1
            endif

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage(512, string3) //(NetIncomingMessageType tp, String text)

		    this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		endif
        

		[instruction error - managed method being called is null]

		if (int32 == 0x2738)
            goto INSN_1850C7B8A
        endif

		[instruction error - managed method being called is null]

		if (int32 == 0x2733)
            goto INSN_1850C7B47
        endif

		[instruction error - managed method being called is null]

		if (int32 == 0x2746)
            goto INSN_1850C7B1E
        endif

		[instruction error - managed method being called is null]
		ulong local29 = 0

		System.String string4 = System.String.Concat()

		[instruction error - managed method being called is null]
		local23 += 1

		INSN_1850C7B1E:
		local23 += 1

		INSN_1850C7B47:

		.LogWarning("Socket threw exception; would block - send buffer full? Increase in NetPeerConfiguration") //(String message)
		local23 += 1

		INSN_1850C7B8A:
		local23 += 1

		if (constant68 == 0)
            goto INSN_1850C7BF1
        endif

		INSN_1850C7BF1:

		System.String string5 = System.String.Concat("Failed to send packet: ", "Failed to send packet: ") //(String str0, String str1)

		[instruction error - managed method being called is null]
		local23 += 1
		ulong local45 = 0

		.DontFragment = local45

		if (local3 != 0)
            goto INSN_1850C7D49
        endif

		if (local23 == 0)
            goto INSN_1850C7C88
        endif
		System.UInt32 local46 = local23 - 1

		if ( != 275)
            goto INSN_1850C7C88
        endif
		return local38

		INSN_1850C7C88:
		throw new System.NullReferenceException()

		INSN_1850C7C92:
		throw new System.IndexOutOfRangeException()

		INSN_1850C7CB1:
		throw new System.IndexOutOfRangeException()

		INSN_1850C7CCF:
		throw new System.IndexOutOfRangeException()

		INSN_1850C7CED:
		throw new System.IndexOutOfRangeException()

		INSN_1850C7D0B:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850C7D49:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void SendPacket(System.Int32 numBytes, System.Net.IPEndPoint target, System.Int32 numMessages, System.Boolean& connectionReset)
		. = 18446744073709551614
		Lidgren.Network.NetPeerStatistics m_statistics = this.m_statistics
		ulong local10 = 0

		System.Net.IPAddress cachedBroadcastAddress = Lidgren.Network.NetUtility.GetCachedBroadcastAddress()

		if (target.m_Address == cachedBroadcastAddress)
		    System.Net.Sockets.Socket m_socket = this.m_socket

		    m_socket.SetSocketOption()
		endif
        
		System.Net.Sockets.Socket m_socket2 = this.m_socket

		System.Int32 int32 = m_socket2.SendTo()

		if ( == int32)
            goto INSN_1850C8352
        endif
		System.Int64 local23 = 5
		System.String[] local24 = new System.String[5]

		if ("Failed to send the full " == 0)
            goto INSN_1850C81DC
        endif

		if ("Failed to send the full " == 0)
            goto INSN_1850C8549
        endif

		INSN_1850C81DC:
		local24[0] = "Failed to send the full "

		System.String string = .ToString()

		if (string == 0)
            goto INSN_1850C8224
        endif

		if (string == 0)
            goto INSN_1850C856D
        endif

		INSN_1850C8224:
		local24[1] = string

		if ("; only " == 0)
            goto INSN_1850C8268
        endif

		if ("; only " == 0)
            goto INSN_1850C858B
        endif

		INSN_1850C8268:
		local24[2] = "; only "

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_1850C82AD
        endif

		if (string2 == 0)
            goto INSN_1850C85A9
        endif

		INSN_1850C82AD:
		local24[3] = string2

		if (" bytes sent in packet!" == 0)
            goto INSN_1850C82F1
        endif

		if (" bytes sent in packet!" == 0)
            goto INSN_1850C85C7
        endif

		INSN_1850C82F1:
		local24[4] = " bytes sent in packet!"

		System.String string3 = System.String.Concat(local24) //(String[] values)
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration

		if (m_configuration == 0)
            goto INSN_1850C8352
        endif

		Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage()

		this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)

		INSN_1850C8352:

		[instruction error - managed method being called is null]

		if (netIncomingMessage == 0x2733)
            goto INSN_1850C842C
        endif

		[instruction error - managed method being called is null]

		if (netIncomingMessage == 0x2746)
            goto INSN_1850C83FF
        endif

		System.String string4 = System.String.Concat("Failed to send packet: ", "Failed to send packet: ") //(String str0, String str1)

		[instruction error - managed method being called is null]

		INSN_1850C83FF:

		INSN_1850C842C:

		.LogWarning("Socket threw exception; would block - send buffer full? Increase in NetPeerConfiguration") //(String message)

		if (constant71 == 0)
            goto INSN_1850C84A5
        endif

		INSN_1850C84A5:
		ulong local47 = 0

		System.String string5 = System.String.Concat("Failed to send packet: ", local47) //(String str0, String str1)

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		.SetSocketOption()

		if (local6 != 0)
            goto INSN_1850C8600
        endif
		return

		INSN_1850C8549:
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		INSN_1850C856D:
		throw new System.IndexOutOfRangeException()

		INSN_1850C858B:
		throw new System.IndexOutOfRangeException()

		INSN_1850C85A9:
		throw new System.IndexOutOfRangeException()

		INSN_1850C85C7:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850C8600:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void FlushDelayedPackets()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void LogWarning(System.String message)
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		if (m_disabledTypes != 1)

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage(512, message) //(NetIncomingMessageType tp, String text)

		    this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void LogError(System.String message)
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		if (m_disabledTypes != 1)

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage(1024, message) //(NetIncomingMessageType tp, String text)

		    this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void InitializePools()
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		ulong local2 = 0
		this.m_storageSlotsUsedCount = local2

		if (m_configuration.m_useMessageRecycling == local2)
		    this.m_storagePool = local2
		    this.m_outgoingMessagesPool = local2
		else
		    System.Collections.Generic.List`1<System.Byte[]> list = new System.Collections.Generic.List`1<System.Byte[]>()

		    list..ctor(16) //(Int32 capacity)
		    this.m_storagePool = list
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> netQueue = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage>()

		    netQueue..ctor(4) //(Int32 initialCapacity)
		    this.m_outgoingMessagesPool = netQueue
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> netQueue2 = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage>()

		    netQueue2..ctor(4) //(Int32 initialCapacity)
		endif
        
		this.m_incomingMessagesPool = netQueue2
		Lidgren.Network.NetPeerConfiguration m_configuration2 = this.m_configuration
		System.Int32 m_recycledCacheMaxCount = m_configuration2.m_recycledCacheMaxCount
		this.m_maxCacheCount = m_recycledCacheMaxCount
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Byte[] GetStorage(System.Int32 minimumCapacityInBytes)
		ulong local4 = 0
		System.Collections.Generic.List`1<System.Byte[]> m_storagePool = this.m_storagePool

		if (m_storagePool != 0)

		    System.Threading.Monitor.Enter()
		    System.Collections.Generic.List`1<System.Byte[]> m_storagePool2 = this.m_storagePool
		    System.Int32 _size = m_storagePool2._size

		    if (local4 < _size)
		        ulong local9 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = m_storagePool2._items
		        T t = _items[local4]

		        if (t != 0)
		            System.Collections.Generic.List`1<System.Byte[]> m_storagePool3 = this.m_storagePool

		            m_storagePool3.set_Item()
		            System.Int32 m_storagePoolBytes = this.m_storagePoolBytes
		            this.m_storagePoolBytes = m_storagePoolBytes
		            local4 += 1
		        else
		            local4 += 1
		        endif
                
		        local4 += 1
		    endif
            

		    if ( == 0)
                goto INSN_1850C31F6
            endif

		    System.Threading.Monitor.Exit(m_storagePool) //(Object obj)

		    INSN_1850C31F6:

		    if (local4 != 0)
                goto INSN_1850C326B
            endif

		    if (local4 == 0)
                goto INSN_1850C3222
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 163)
                goto INSN_1850C3222
            endif
		    return local4

		    INSN_1850C3222:
		endif
        
		System.Byte[] local18 = new System.Byte[minimumCapacityInBytes]
		return local18
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850C326B:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void Recycle(System.Byte[] storage)
		ulong local3 = 0
		System.Collections.Generic.List`1<System.Byte[]> m_storagePool = this.m_storagePool

		if (m_storagePool != 0)

		    if (storage != 0)

		        System.Threading.Monitor.Enter(m_storagePool, local3) //(Object obj, Boolean& lockTaken)
		        System.Collections.Generic.List`1<System.Byte[]> m_storagePool2 = this.m_storagePool
		        System.Int32 _size = m_storagePool2._size

		        if (local3 < _size)
		            System.Collections.Generic.List`1<System.Byte[]> m_storagePool3 = this.m_storagePool
		            ulong local9 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()

		            if ("{il2cpp array field local10->}" != 0)
		                local3 += 1
		            endwhile
                    
		            goto INSN_1850C6B84
                    
		            System.Int32 length = storage.Length
		            System.Collections.Generic.List`1<System.Byte[]> m_storagePool4 = this.m_storagePool

		            m_storagePool4.set_Item(local3, storage) //(Int32 index, T value)
		        else
		            System.Collections.Generic.List`1<System.Byte[]> m_storagePool5 = this.m_storagePool
		            System.Int32 _size2 = m_storagePool5._size

		            if (_size2 < this.m_maxCacheCount)
		                System.Int32 length2 = storage.Length

		                m_storagePool5.Add(storage) //(T item)
		            else
		                  = .
		                System.Collections.Generic.List`1<System.Byte[]> m_storagePool6 = this.m_storagePool
		                  = m_storagePool6.
		                System.Int32 m_storagePoolBytes = this.m_storagePoolBytes
		                System.Collections.Generic.List`1<System.Byte[]> m_storagePool7 = this.m_storagePool
		                this.m_storagePoolBytes = m_storagePoolBytes
		                System.Int32 length3 = storage.Length
		                length3 += m_storagePoolBytes
		                this.m_storagePoolBytes = length3
		                System.Collections.Generic.List`1<System.Byte[]> m_storagePool8 = this.m_storagePool

		                m_storagePool8.set_Item()
		            endif
                    

		            if ( == 0)
                        goto INSN_1850C6CD3
                    endif

		            System.Threading.Monitor.Exit(m_storagePool) //(Object obj)

		            INSN_1850C6CD3:

		            if (local24 != 0)
                        goto INSN_1850C6D36
                    endif
		        endif
                
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1850C6D36:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetOutgoingMessage CreateMessage(System.String content)

		[instruction error - managed method being called is null]

		if ( == 0)
		    System.Int32 m_stringLength = content.m_stringLength
		    m_stringLength += 2
		else
		    System.Int64 local4 = 1
		endif
        

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage = this.CreateMessage(local4) //(Int32 initialCapacity)

		netOutgoingMessage.Write(content) //(String source)
		return netOutgoingMessage
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetOutgoingMessage CreateMessage(System.Int32 initialCapacity)
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_outgoingMessagesPool = this.m_outgoingMessagesPool

		if (m_outgoingMessagesPool != 0)

		    System.Boolean boolean = m_outgoingMessagesPool.TryDequeue()

		    if (boolean != False)
		    else
		        Lidgren.Network.NetOutgoingMessage netOutgoingMessage = new Lidgren.Network.NetOutgoingMessage()

		        netOutgoingMessage..ctor()
		    endif
            

		    if (initialCapacity <= 0)
                goto INSN_1850C20EF
            endif

		    System.Byte[] storage = this.GetStorage(initialCapacity) //(Int32 minimumCapacityInBytes)
		    netOutgoingMessage.m_data = storage

		    INSN_1850C20EF:
		    return netOutgoingMessage
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetIncomingMessage CreateIncomingMessage(Lidgren.Network.NetIncomingMessageType tp, System.Byte[] useStorageData)
		System.Int32 local3 = tp.value__
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_incomingMessagesPool = this.m_incomingMessagesPool

		if (m_incomingMessagesPool != 0)

		    System.Boolean boolean = m_incomingMessagesPool.TryDequeue()

		    if (boolean != False)
		        local5. = local3
		    else
		        Lidgren.Network.NetIncomingMessage netIncomingMessage = new Lidgren.Network.NetIncomingMessage()

		        netIncomingMessage..ctor()
		        netIncomingMessage.m_incomingMessageType = local3
		    endif
            
		    netIncomingMessage.m_data = useStorageData
		    return netIncomingMessage
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetIncomingMessage CreateIncomingMessage(Lidgren.Network.NetIncomingMessageType tp, System.Int32 minimumByteSize)
		System.Int32 local3 = tp.value__
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_incomingMessagesPool = this.m_incomingMessagesPool

		if (m_incomingMessagesPool != 0)

		    System.Boolean boolean = m_incomingMessagesPool.TryDequeue()

		    if (boolean != False)
		        local5. = local3
		    else
		        Lidgren.Network.NetIncomingMessage netIncomingMessage = new Lidgren.Network.NetIncomingMessage()

		        netIncomingMessage..ctor()
		        netIncomingMessage.m_incomingMessageType = local3
		    endif
            

		    System.Byte[] storage = this.GetStorage(minimumByteSize) //(Int32 minimumCapacityInBytes)
		    netIncomingMessage.m_data = storage
		    return netIncomingMessage
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void Recycle(Lidgren.Network.NetIncomingMessage msg)

		if (this.m_incomingMessagesPool != 0)

		    if (msg != 0)
		        System.Byte[] m_data = msg.m_data
		        ulong local3 = 0
		        msg.m_data = local3

		        this.Recycle(m_data) //(Byte[] storage)
		        msg.m_senderConnection = local3
		        msg.m_readPosition = local3
		        msg.m_receivedMessageType = 128
		        msg.m_bitLength = local3
		        msg.m_isFragment = local3
		        Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_incomingMessagesPool = this.m_incomingMessagesPool

		        System.Int32 count = m_incomingMessagesPool.Count

		        if (count < this.m_maxCacheCount)
		            Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_incomingMessagesPool2 = this.m_incomingMessagesPool

		            m_incomingMessagesPool2.Enqueue(msg) //(T item)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void Recycle(Lidgren.Network.NetOutgoingMessage msg)

		if (this.m_outgoingMessagesPool != 0)
		    ulong local2 = 0
		    msg.m_recyclingCount = local2
		    msg.m_data = local2

		    if (msg.m_fragmentGroup == local2)

		        this.Recycle()
		    endif
            
		    msg.m_bitLength = local2
		    msg.m_fragmentGroup = local2
		    msg.m_messageType = 128
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_outgoingMessagesPool = this.m_outgoingMessagesPool

		    System.Int32 count = m_outgoingMessagesPool.Count

		    if (count >= this.m_maxCacheCount)
                goto INSN_1850C6E23
            endif
		    Lidgren.Network.NetQueue`1<Lidgren.Network.NetOutgoingMessage> m_outgoingMessagesPool2 = this.m_outgoingMessagesPool

		    m_outgoingMessagesPool2.Enqueue(msg) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetIncomingMessage CreateIncomingMessage(Lidgren.Network.NetIncomingMessageType tp, System.String text)
		System.Int32 local3 = tp.value__

		[instruction error - managed method being called is null]

		if (String == 0)
		    ulong local5 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.Int32 byteCount = uTF8.GetByteCount(text) //(String s)
		    System.Boolean local9 = byteCount > 127
		    local9 += 1

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage()

		    netIncomingMessage.Write(text) //(String source)
		    return netIncomingMessage
		endif
        
		System.Int32 1 = 1

		Lidgren.Network.NetIncomingMessage netIncomingMessage2 = this.CreateIncomingMessage()
		System.String empty = System.String.Empty
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetSendResult SendMessage(Lidgren.Network.NetOutgoingMessage msg, Lidgren.Network.NetConnection recipient, Lidgren.Network.NetDeliveryMethod method)
		ulong local4 = 0

		Lidgren.Network.NetSendResult netSendResult = this.SendMessage(msg, recipient, method, local4) //(NetOutgoingMessage msg, NetConnection recipient, NetDeliveryMethod method, Int32 sequenceChannel)
		return netSendResult



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetSendResult SendMessage(Lidgren.Network.NetOutgoingMessage msg, Lidgren.Network.NetConnection recipient, Lidgren.Network.NetDeliveryMethod method, System.Int32 sequenceChannel)

		if (msg != 0)

		    if (recipient != 0)

		        if (constant6 < 32)

		            if (msg.m_isSent == False)
		                msg.m_isSent = True

		                if (NetConnection[] > 1)
		                else
		                    Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		                    System.Boolean local8 = m_configuration.m_unreliableSizeBehaviour != 1
		                endif
                        
		                System.Int32 m_bitLength = msg.m_bitLength
		                System.Int64 local10 = 1
		                m_bitLength += 7
		                m_bitLength += 5

		                if (local10 != 0)
                            goto INSN_1850C7E96
                        endif

		                if (recipient.m_status != 5)
                            goto INSN_1850C7E92
                        endif
		                Lidgren.Network.NetConnection[] local11 = new Lidgren.Network.NetConnection[1]
		                local11[0] = recipient

		                Lidgren.Network.NetSendResult netSendResult = this.SendFragmentedMessage()
		                return netSendResult

		                INSN_1850C7E92:

		                INSN_1850C7E96:

		                System.Int32 int32 = System.Threading.Interlocked.Increment()

		                Lidgren.Network.NetSendResult netSendResult2 = recipient.EnqueueMessage()
		            endif
                    
		            System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		            argumentNullException..ctor("msg") //(String paramName)
		        endif
                
		        Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		        netException..ctor("This message has already been sent! Use NetPeer.SendMessage() to send to multiple recipients efficiently") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	static System.Int32 GetMTU(System.Collections.Generic.IList`1<Lidgren.Network.NetConnection> recipients)
		System.Int64 local2 = 0x7FFFFFFF
		ulong local3 = 0

		if (IList`1 > 0)

		    if (local3 < local4)
		        local3 += local3

		        if (local3 == local4)
                    goto INSN_1850C2F34
                endif
		        local3 += 1
		    endif
            
		      = local3.
		      = local3.
		    local3 += 1
		endif
        
		return local2

		INSN_1850C2F34:
		 += ICollection`1
		local2 += 312
		local2 += 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetPeerStatus get_Status()
		Lidgren.Network.NetPeerStatus m_status = this.m_status
		return m_status



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Int32 get_ConnectionsCount()
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = this.m_connections
		System.Int32 _size = m_connections._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetPeerStatistics get_Statistics()
		Lidgren.Network.NetPeerStatistics m_statistics = this.m_statistics
		return m_statistics



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetPeerConfiguration get_Configuration()
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		return m_configuration



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void .ctor(Lidgren.Network.NetPeerConfiguration config)
		System.Object object = new System.Object()

		object..ctor()
		this.m_initializeLock = object
		this.m_lastSocketBind = 0xC7EFFFFFE0000000
		System.Object object2 = new System.Object()

		object2..ctor()
		this.m_messageReceivedEventCreationLock = object2

		this.FlushDelayedPackets()
		this.m_configuration = config
		Lidgren.Network.NetPeerStatistics netPeerStatistics = new Lidgren.Network.NetPeerStatistics()

		netPeerStatistics.FlushToDisk()
		netPeerStatistics.m_peer = this
		ulong local9 = 0
		netPeerStatistics.m_sentPackets = local9
		netPeerStatistics.m_sentMessages = local9
		netPeerStatistics.m_receivedFragments = local9
		netPeerStatistics.m_receivedBytes = local9
		netPeerStatistics.m_bytesAllocated = local9
		this.m_statistics = netPeerStatistics
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> netQueue = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage>()
		System.Int32 4 = 4

		netQueue..ctor(4) //(Int32 initialCapacity)
		this.m_releasedIncomingMessages = netQueue
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>> netQueue2 = new Lidgren.Network.NetQueue`1<Lidgren.Network.NetTuple`2<System.Net.IPEndPoint,Lidgren.Network.NetOutgoingMessage>>()
		System.Int32 2 = 2

		netQueue2..ctor(2) //(Int32 initialCapacity)
		this.m_unsentUnconnectedMessages = netQueue2
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> list = new System.Collections.Generic.List`1<Lidgren.Network.NetConnection>()

		list..ctor()
		this.m_connections = list
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> dictionary = new System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection>()

		dictionary..ctor()
		this.m_connectionLookup = dictionary
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection>()

		dictionary2..ctor()
		this.m_handshakes = dictionary2
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		System.Net.IPAddress m_localAddress = m_configuration.m_localAddress

		if (m_localAddress.IPv6Any != 23)
		    System.Net.IPAddress iPAddress = System.Net.IPAddress.Any
		else
		    System.Net.IPAddress iPv6Any = System.Net.IPAddress.IPv6Any
		endif
        
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()
		ulong local21 = 0

		iPEndPoint..ctor(iPv6Any, local21) //(IPAddress address, Int32 port)
		this.m_senderRemote = iPEndPoint
		this.m_status = local9
		System.Collections.Generic.Dictionary`2<Lidgren.Network.NetConnection,System.Collections.Generic.Dictionary`2<System.Int32,Lidgren.Network.ReceivedFragmentGroup>> dictionary3 = new System.Collections.Generic.Dictionary`2<Lidgren.Network.NetConnection,System.Collections.Generic.Dictionary`2<System.Int32,Lidgren.Network.ReceivedFragmentGroup>>()

		dictionary3..ctor()
		this.m_receivedFragmentGroups = dictionary3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void Start()
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration

		if (this.m_status == 0)
		    this.m_status = 1
		    System.String m_networkThreadName = m_configuration.m_networkThreadName

		    System.Boolean boolean = System.String.Equals(m_networkThreadName, "Lidgren network thread") //(String a, String b)

		    if (boolean != False)

		        System.Int32 int32 = System.Threading.Interlocked.Increment()
		        Lidgren.Network.NetPeerConfiguration m_configuration2 = this.m_configuration

		        System.String string = .ToString()

		        System.String string2 = System.String.Concat("Lidgren network thread ", string) //(String str0, String str1)

		        if (m_configuration2.m_isLocked != False)
                    goto INSN_1850C88FA
                endif
		        m_configuration2.m_networkThreadName = string2
		    endif
            

		    this.InitializeNetwork()
		    System.Threading.ThreadStart threadStart = new System.Threading.ThreadStart()

		    threadStart..ctor(this, {'NetworkLoop' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Threading.Thread thread = new System.Threading.Thread()

		    thread..ctor(threadStart) //(ThreadStart start)
		    this.m_networkThread = thread
		    Lidgren.Network.NetPeerConfiguration m_configuration3 = this.m_configuration
		    System.Threading.Thread m_networkThread = this.m_networkThread
		    System.String m_networkThreadName2 = m_configuration3.m_networkThreadName

		    m_networkThread.Name = m_networkThreadName2
		    System.Threading.Thread m_networkThread2 = this.m_networkThread

		    m_networkThread2.IsBackground = True
		    System.Threading.Thread m_networkThread3 = this.m_networkThread

		    m_networkThread3.Start()
		    Lidgren.Network.NetUPnP m_upnp = this.m_upnp

		    if (m_upnp == 0)
                goto INSN_1850C8876
            endif

		    m_upnp.Discover(this) //(NetPeer peer)

		    INSN_1850C8876:
		    System.Int32 50 = 50

		    Lidgren.Network.NetUtility.Sleep(50) //(Int32 milliseconds)
		    return
		endif
        
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		if (m_disabledTypes == 1)
            goto INSN_1850C889E
        endif

		Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage(512, "Start() called on already running NetPeer - ignoring.") //(NetIncomingMessageType tp, String text)

		this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		return
		throw new System.NullReferenceException()

		INSN_1850C88FA:
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("NetworkThreadName may not be set after the NetPeer which uses the configuration has been started") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetIncomingMessage ReadMessage()
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_releasedIncomingMessages = this.m_releasedIncomingMessages

		System.Boolean boolean = m_releasedIncomingMessages.TryDequeue()

		if (boolean != False)

		    if ( == 1)
		          = local2.
		          = local2.
		        System.Int32 8 = 8

		        System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte()
		          = local2.
		        local2. = byte
		    endif
            
		    return local2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Int32 ReadMessages(System.Collections.Generic.IList`1<Lidgren.Network.NetIncomingMessage> addTo)
		Lidgren.Network.NetQueue`1<Lidgren.Network.NetIncomingMessage> m_releasedIncomingMessages = this.m_releasedIncomingMessages

		System.Int32 int32 = m_releasedIncomingMessages.TryDrain(addTo) //(IList`1 addTo)

		if (int32 > 0)
		    ulong local4 = 0

		    if (local4 < local5)
		        local4 += local4

		        if (local4 == local5)
                    goto INSN_1850C53A2
                endif
		        local4 += 1
		    endif
            
		      = local4.
		    local4 -= int32
		    local4 += local4

		    if (local4 >= local7)
                goto INSN_1850C532B
            endif
		    local4 += local4

		    if (local4 == local7)
                goto INSN_1850C53BC
            endif
		    local4 += 1

		    INSN_1850C532B:
		      = local4.

		    if ( != 1)
                goto INSN_1850C537C
            endif
		      = local4.
		      = local4.
		    System.Int32 8 = 8

		    System.Byte byte = Lidgren.Network.NetBitWriter.ReadByte()
		      = local4.
		    addTo. = byte

		    INSN_1850C537C:
		    local4 += 1
		endwhile
        
		goto INSN_1850C53D6
        
		return int32

		INSN_1850C53A2:
		 += 8
		int32 += 312
		int32 += constant13

		INSN_1850C53BC:
		 += 8
		int32 += 312
		int32 += constant13

		INSN_1850C53D6:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void SendLibrary(Lidgren.Network.NetOutgoingMessage msg, System.Net.IPEndPoint recipient)
		System.Byte[] m_sendBuffer = this.m_sendBuffer
		ulong local5 = 0
		ulong local7 = 0

		System.Int32 int32 = msg.Encode(m_sendBuffer, local7, local5) //(Byte[] intoBuffer, Int32 ptr, Int32 sequenceNumber)

		this.SendPacket()
		msg.m_recyclingCount = 0

		this.Recycle(msg) //(NetOutgoingMessage msg)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	static System.Net.IPEndPoint GetNetEndPoint(System.String host, System.Int32 port)

		System.Net.IPAddress iPAddress = Lidgren.Network.NetUtility.Resolve(host) //(String ipOrHost)

		if (iPAddress != 0)
		    System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		    iPEndPoint..ctor(iPAddress, port) //(IPAddress address, Int32 port)
		    return iPEndPoint
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Could not resolve host") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetConnection Connect(System.String host, System.Int32 port)

		System.Net.IPAddress iPAddress = Lidgren.Network.NetUtility.Resolve(host) //(String ipOrHost)

		if (iPAddress != 0)
		    System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		    iPEndPoint..ctor(iPAddress, port) //(IPAddress address, Int32 port)

		    System.Boolean boolean = base.HasLineInfo()
		    return boolean
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Could not resolve host") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	Lidgren.Network.NetConnection Connect(System.Net.IPEndPoint remoteEndPoint, Lidgren.Network.NetOutgoingMessage hailMessage)
		. = 18446744073709551614
		ulong local4 = 0

		if (remoteEndPoint != 0)
		    Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration

		    if (m_configuration.m_dualStack != local4)

		        System.Net.IPEndPoint iPEndPoint = Lidgren.Network.NetUtility.MapToIPv6(remoteEndPoint) //(IPEndPoint endPoint)
		    endif
            
		    System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = this.m_connections

		    System.Threading.Monitor.Enter()

		    if (this.m_status == 0)
                goto INSN_1850C1B5E
            endif
		    System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_connectionLookup = this.m_connectionLookup
		    throw new System.NullReferenceException()

		    if (local11 != 0)
                goto INSN_1850C1B11
            endif
		    System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes = this.m_handshakes

		    System.Boolean boolean = m_handshakes.TryGetValue(remoteEndPoint, local4) //(TKey key, TValue& value)

		    if (boolean != False)
                goto INSN_1850C1990
            endif
		    Lidgren.Network.NetConnection netConnection = new Lidgren.Network.NetConnection()

		    netConnection..ctor(this, remoteEndPoint) //(NetPeer peer, IPEndPoint remoteEndPoint)
		    System.Int32 1 = 1

		    netConnection.SetStatus(1, "user called connect") //(NetConnectionStatus status, String reason)
		    netConnection.m_localHailMessage = hailMessage
		    netConnection.m_connectRequested = True
		    netConnection.m_connectionInitiator = True
		    System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes2 = this.m_handshakes
		    throw new System.NullReferenceException()

		    INSN_1850C1990:
		    System.Int32 152 = 152

		    if (local18 != 1)
                goto INSN_1850C19B4
            endif
		    local4. = local18

		    INSN_1850C19B4:

		    if (local18 != 4)
                goto INSN_1850C19F9
            endif
		    ulong local19 = 0

		    System.Double now = Lidgren.Network.NetTime.Now
		    ulong local22 = 0

		    local4.SendConnectResponse(now, local22) //(Double now, Boolean onLibraryThread)

		    INSN_1850C19F9:

		    System.String string = local18.ToString()
		    local24 = local18

		    System.String string2 = System.String.Concat("Weird situation; Connect() already in progress to remote endpoint; but hs status is ", string) //(String str0, String str1)

		    this.LogWarning(string2) //(String message)

		    if ( == 0)
                goto INSN_1850C1A82
            endif

		    System.Threading.Monitor.Exit(m_connections) //(Object obj)

		    INSN_1850C1A82:

		    if (constant49 != 0)
                goto INSN_1850C1BA7
            endif
		    return local4
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("remoteEndPoint") //(String paramName)
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850C1B11:
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Already connected to that endpoint!") //(String message)
		throw new System.NullReferenceException()

		INSN_1850C1B5E:
		Lidgren.Network.NetException netException2 = new Lidgren.Network.NetException()

		netException2..ctor("Must call Start() first") //(String message)

		INSN_1850C1BA7:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void RawSend(System.Byte[] arr, System.Int32 offset, System.Int32 length, System.Net.IPEndPoint destination)
		System.Byte[] m_sendBuffer = this.m_sendBuffer
		ulong local8 = 0

		System.Array.Copy(arr, offset, m_sendBuffer, local8, length) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		offset = length

		this.SendPacket()
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void ThrowOrLog(System.String message)
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		if (m_disabledTypes != 1)

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = this.CreateIncomingMessage(1024, message) //(NetIncomingMessageType tp, String text)

		    this.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeer
	System.Void Shutdown(System.String bye)

		if (this.m_socket != 0)
		    this.m_shutdownReason = bye
		    this.m_status = 3
		endif
        
		return


