Type: NetClient


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetClient
	Lidgren.Network.NetConnection get_ServerConnection()
		ulong local2 = 0
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = this.m_connections

		if ( > local2)
		    System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections2 = this.m_connections

		    if ( <= local2)
		        ulong local5 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    endif
            
		    T[] _items = m_connections2._items
		    T local7 = _items[0]
		    ulong local8 = 0
		    return local8
		endif
        
		return local2
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetClient
	Lidgren.Network.NetConnectionStatus get_ConnectionStatus()

		Lidgren.Network.NetConnection serverConnection = this.ServerConnection

		if (serverConnection != 0)
		    Lidgren.Network.NetConnectionStatus m_visibleStatus = serverConnection.m_visibleStatus
		    return m_visibleStatus
		endif
        
		return 7



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetClient
	System.Void .ctor(Lidgren.Network.NetPeerConfiguration config)

		base..ctor(config) //(NetPeerConfiguration config)
		config.m_acceptIncomingConnections = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetClient
	Lidgren.Network.NetConnection Connect(System.Net.IPEndPoint remoteEndPoint, Lidgren.Network.NetOutgoingMessage hailMessage)
		. = 18446744073709551614
		ulong local3 = 0
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections = this.m_connections

		System.Threading.Monitor.Enter(m_connections, local3) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<Lidgren.Network.NetConnection> m_connections2 = this.m_connections
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration

		if (m_configuration != 0)

		    Lidgren.Network.NetIncomingMessage netIncomingMessage = base.CreateIncomingMessage(512, "Connect attempt failed; Already connected") //(NetIncomingMessageType tp, String text)

		    base.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		endif
        

		if ( == 0)
            goto INSN_1850B9C70
        endif

		System.Threading.Monitor.Exit(m_connections) //(Object obj)

		INSN_1850B9C70:

		if (constant15 != 0)
            goto INSN_1850B9DD2
        endif

		if (local15 == 0)
            goto INSN_1850B9C9A
        endif
		System.UInt32 local17 = local15 - 1

		if (m_connections == 125)
            goto INSN_1850B9D87
        endif

		INSN_1850B9C9A:

		System.Threading.Monitor.Enter()

		System.Int32 count = m_connections.Count
		local17 += 1
		  = local17.

		if (local17 == 0)
            goto INSN_1850B9D33
        endif

		Lidgren.Network.NetIncomingMessage netIncomingMessage2 = .CreateIncomingMessage(512, "Connect attempt failed; Handshake already in progress") //(NetIncomingMessageType tp, String text)

		.ReleaseMessage(netIncomingMessage2) //(NetIncomingMessage msg)

		INSN_1850B9D33:
		local17 += 1

		if ( == 0)
            goto INSN_1850B9D71
        endif

		System.Threading.Monitor.Exit(m_connections) //(Object obj)

		INSN_1850B9D71:

		if (constant29 != 0)
            goto INSN_1850B9DE8
        endif

		if (local17 == 0)
            goto INSN_1850B9D9A
        endif
		System.UInt32 local27 = local17 - 1

		if ( != 125)
            goto INSN_1850B9D9A
        endif

		INSN_1850B9D87:
		ulong local28 = 0
		return local28

		INSN_1850B9D9A:

		Lidgren.Network.NetConnection netConnection = .Connect()
		return netConnection
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850B9DD2:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1850B9DE8:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetClient
	System.Void Disconnect(System.String byeMessage)
		ulong local4 = 0
		ulong local5 = 0

		Lidgren.Network.NetConnection serverConnection = this.ServerConnection

		if (serverConnection != 0)
		    Lidgren.Network.NetConnectionStatus m_status = serverConnection.m_status

		    if (m_status != 0)

		        if (m_status != 7)
		            serverConnection.m_disconnectMessage = byeMessage
		            Lidgren.Network.NetConnectionStatus m_status2 = serverConnection.m_status

		            if (m_status2 != 7)

		                if (m_status2 != 0)
		                    System.Int32 6 = 6

		                    serverConnection.SetStatus(6, byeMessage) //(NetConnectionStatus status, String reason)
		                endif
                        
		                serverConnection.m_handshakeAttempts = local5
		                serverConnection.m_disconnectRequested = True
		            endif
                    
		            return
		        endif
                
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes = this.m_handshakes

		        System.Threading.Monitor.Enter()
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes2 = this.m_handshakes

		        System.Int32 count = m_handshakes2.Count

		        if (count <= 0)
                    goto INSN_1850BA077
                endif
		        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Lidgren.Network.NetConnection> m_handshakes3 = this.m_handshakes

		        System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		        System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_1850BA01D
                endif
		          = local4.

		        if (boolean == False)
                    goto INSN_1850B9FB0
                endif

		        if (boolean == True)
                    goto INSN_1850B9FB0
                endif
		        System.Int32 24 = 24
		          = local4.

		        if (boolean == True)
                    goto INSN_1850BA012
                endif

		        if (boolean == False)
                    goto INSN_1850BA012
                endif
		        System.Int32 6 = 6

		        local4.SetStatus(6, byeMessage) //(NetConnectionStatus status, String reason)

		        INSN_1850BA012:
		        local4. = local5
		        local4. = 257

		        INSN_1850BA01D:
		        local5 += 1

		        .Dispose()

		        if (constant37 != 0)
                    goto INSN_1850BA127
                endif

		        if (local5 == 0)
                    goto INSN_1850BA077
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 133)
                    goto INSN_1850BA077
                endif

		        INSN_1850BA077:
		        local5 += 1

		        if ( == 0)
                    goto INSN_1850BA0B8
                endif

		        System.Threading.Monitor.Exit(m_handshakes) //(Object obj)

		        INSN_1850BA0B8:

		        if (constant45 != 0)
                    goto INSN_1850BA13C
                endif

		        if (local5 == 0)
                    goto INSN_1850BA0D5
                endif
		        System.Int32 -1 = 4294967295

		        if ( == 133)
                    goto INSN_1850B9F14
                endif

		        INSN_1850BA0D5:

		        if (-1 == 1)
                    goto INSN_1850B9F14
                endif

		        Lidgren.Network.NetIncomingMessage netIncomingMessage = .CreateIncomingMessage(512, "Disconnect requested when not connected!") //(NetIncomingMessageType tp, String text)

		        .ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1850BA127:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1850BA13C:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetClient
	Lidgren.Network.NetSendResult SendMessage(Lidgren.Network.NetOutgoingMessage msg, Lidgren.Network.NetDeliveryMethod method)

		Lidgren.Network.NetConnection serverConnection = this.ServerConnection

		if (serverConnection != 0)
		    Lidgren.Network.NetPeer m_peer = serverConnection.m_peer
		    ulong local6 = 0

		    Lidgren.Network.NetSendResult netSendResult = m_peer.SendMessage(msg, serverConnection, method, local6) //(NetOutgoingMessage msg, NetConnection recipient, NetDeliveryMethod method, Int32 sequenceChannel)
		    return netSendResult
		endif
        
		Lidgren.Network.NetPeerConfiguration m_configuration = this.m_configuration
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = m_configuration.m_disabledTypes

		if (m_disabledTypes == 1)
            goto INSN_1850BA207
        endif

		Lidgren.Network.NetIncomingMessage netIncomingMessage = base.CreateIncomingMessage(512, "Cannot send message, no server connection!") //(NetIncomingMessageType tp, String text)

		base.ReleaseMessage(netIncomingMessage) //(NetIncomingMessage msg)

		INSN_1850BA207:
		ulong local13 = 0
		return local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetClient
	System.String ToString()

		Lidgren.Network.NetConnection serverConnection = this.ServerConnection

		if (serverConnection != 0)

		    System.String string = serverConnection.ToString()
		endif
        

		System.String string2 = System.String.Concat()
		return string2


