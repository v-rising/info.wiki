Type: DiscoveryClient


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Void .ctor()

		base..ctor()
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> dictionary = new System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData>()

		dictionary..ctor(32) //(Int32 capacity)
		this.FoundServers = dictionary
		Lidgren.Network.NetPeerConfiguration netPeerConfiguration = new Lidgren.Network.NetPeerConfiguration()

		netPeerConfiguration..ctor("ProjectM") //(String appIdentifier)

		netPeerConfiguration.DisableMessageType(256) //(NetIncomingMessageType type)

		netPeerConfiguration.NetworkThreadName = "ServerDiscovery Network Thread"
		Lidgren.Network.NetClient netClient = new Lidgren.Network.NetClient()

		netClient..ctor(netPeerConfiguration) //(NetPeerConfiguration config)
		this._NetClient = netClient
		Lidgren.Network.NetClient _NetClient = this._NetClient

		_NetClient.Start()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Void ClearFoundServers()
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> foundServers = this.FoundServers

		foundServers.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Void SendDiscoverMessages(System.Nullable`1<System.UInt64> platformId)
		ulong local2 = 0

		if ( != local2)
		    Lidgren.Network.NetClient _NetClient = this._NetClient
		    System.Int32 8 = 8

		    Lidgren.Network.NetOutgoingMessage netOutgoingMessage = _NetClient.CreateMessage(8) //(Int32 initialCapacity)
		    ulong local7 = 0

		    netOutgoingMessage.Write(local7) //(Byte source)

		    System.UInt64 value = platformId.Value

		    netOutgoingMessage.Write(value) //(UInt64 source)
		endif
        
		Lidgren.Network.NetClient _NetClient2 = this._NetClient

		_NetClient2.DiscoverLocalPeers(0x2694, local2) //(Int32 serverPort, NetOutgoingMessage um)
		Lidgren.Network.NetClient _NetClient3 = this._NetClient

		_NetClient3.FlushSendQueue()
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> foundServers = this.FoundServers

		foundServers.Clear()
		ulong local15 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Void SendDiscoveryMessages(System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> serverList, System.Boolean discoverLocalPeers, System.Boolean clearFoundServers, System.Nullable`1<System.UInt64> platformId, System.Boolean clearRequestedServers)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0

		if (discoverLocalPeers != False)
		    Lidgren.Network.NetClient _NetClient = this._NetClient
		    System.Int32 8 = 8

		    Lidgren.Network.NetOutgoingMessage netOutgoingMessage = _NetClient.CreateMessage(8) //(Int32 initialCapacity)
		    ulong local12 = 0

		    netOutgoingMessage.Write(local12) //(Byte source)

		    System.UInt64 value = .Value

		    netOutgoingMessage.Write(value) //(UInt64 source)
		    Lidgren.Network.NetClient _NetClient2 = this._NetClient

		    _NetClient2.DiscoverLocalPeers(0x2694, netOutgoingMessage) //(Int32 serverPort, NetOutgoingMessage um)
		endif
        

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1849D4FB4
        endif
		Lidgren.Network.NetClient _NetClient3 = this._NetClient
		System.Int32 8 = 8

		Lidgren.Network.NetOutgoingMessage netOutgoingMessage2 = _NetClient3.CreateMessage(8) //(Int32 initialCapacity)
		ulong local24 = 0

		netOutgoingMessage2.Write(local24) //(Byte source)

		System.UInt64 value2 = .Value

		netOutgoingMessage2.Write(value2) //(UInt64 source)
		Lidgren.Network.NetClient _NetClient4 = this._NetClient
		  = local6.
		  = local6.

		System.Boolean boolean2 = _NetClient4.DiscoverKnownPeer()

		if (constant26 == 0)
            goto INSN_1849D4EC0
        endif
		  = local6.
		  = local6.
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor()
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> foundServers = this.FoundServers

		System.Boolean boolean3 = foundServers.Remove(iPEndPoint) //(TKey key)

		INSN_1849D4FB4:

		.Dispose()

		if (local33 != 0)
            goto INSN_1849D5099
        endif

		.FlushSendQueue()

		if ( == 0)
            goto INSN_1849D501F
        endif

		.Clear()

		INSN_1849D501F:
		ulong local35 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		return
		throw new System.NullReferenceException()

		INSN_1849D5099:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Boolean TryGetServer(System.String ip, System.Int32 port, ProjectM.Network.ServerDiscoveryData& serverData)

		System.Boolean boolean = System.Net.IPAddress.TryParse()

		if (boolean == False)
		    ulong local8 = 0
		    return local8
		endif
        
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor()
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> foundServers = this.FoundServers

		System.Boolean boolean2 = foundServers.TryGetValue()
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Boolean TryGetServer(System.Net.IPAddress ipAdress, System.Int32 port, ProjectM.Network.ServerDiscoveryData& serverData)
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor(ipAdress, port) //(IPAddress address, Int32 port)
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> foundServers = this.FoundServers

		System.Boolean boolean = foundServers.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Boolean TryGetServer(System.Net.IPEndPoint ipEndPoint, ProjectM.Network.ServerDiscoveryData& serverData)
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> foundServers = this.FoundServers

		System.Boolean boolean = foundServers.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Void Update()
		ulong local2 = 0
		ulong local4 = 0
		Lidgren.Network.NetClient _NetClient = this._NetClient

		Lidgren.Network.NetIncomingMessage netIncomingMessage = _NetClient.ReadMessage()

		if (netIncomingMessage != 0)
		    Lidgren.Network.NetIncomingMessageType m_incomingMessageType = netIncomingMessage.m_incomingMessageType

		    if (m_incomingMessageType > 128)

		        if (m_incomingMessageType != 256)

		            if (m_incomingMessageType == 512)

		                System.String string = netIncomingMessage.ReadString()

		                UnityEngine.Debug.LogWarning(string) //(Object message)
		            else

		                if (m_incomingMessageType == 1024)

		                    System.String string2 = netIncomingMessage.ReadString()

		                    UnityEngine.Debug.LogError(string2) //(Object message)
		                else

		                    if (m_incomingMessageType == 64)
		                        ulong local15 = 0

		                        ..ctor()
		                        ulong local17 = 0

		                        ..ctor(local15, 0x2000, local17) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)
		                        System.Net.IPEndPoint m_senderEndPoint = netIncomingMessage.m_senderEndPoint

		                        ProjectM.Network.ServerDiscoveryData.Deserialize()

		                        if ( == 0)
                                    goto INSN_1849D5650
                                endif
		                        System.Net.IPAddress m_Address = m_senderEndPoint.m_Address

		                        System.String string3 = m_Address.ToString()
		                        System.Int32 m_Port = m_senderEndPoint.m_Port
		                        ulong local23 = 0

		                        System.Double now = Lidgren.Network.NetTime.Now
		                        System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> foundServers = this.FoundServers

		                        foundServers.set_Item()
		                    else

		                        if (m_incomingMessageType == 128)
		                        endif
                                

		                        System.String string4 = netIncomingMessage.ReadString()

		                        UnityEngine.Debug.Log(string4) //(Object message)
		                    endif
                            
		                    local4 += 1

		                    UnityEngine.Debug.LogException()
		                    local4 += 1

		                    .Recycle(netIncomingMessage) //(NetIncomingMessage msg)

		                    if (local4 != 0)
                                goto INSN_1849D576C
                            endif

		                    if (local4 != 0)
		                        System.Int32 -1 = 4294967295

		                        if ( == 260)
		                        endif
                                
		                        return
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_1849D576C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DiscoveryClient
	System.Void Shutdown()
		Lidgren.Network.NetClient _NetClient = this._NetClient
		System.String empty = System.String.Empty

		_NetClient.Shutdown(empty) //(String bye)
		return
		throw new System.NullReferenceException()


