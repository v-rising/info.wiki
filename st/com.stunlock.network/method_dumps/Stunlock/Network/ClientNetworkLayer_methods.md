Type: ClientNetworkLayer


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	Stunlock.Network.ClientConnectState get_ConnectState()
		Stunlock.Network.ClientConnectState _ConnectState = this._ConnectState
		return _ConnectState



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	Stunlock.Network.ClientConnectData get_ConnectionData()
		ulong local1 = 0

		if (local1 < local2)
		    local1 += local1
		    local1 += 1
		endif
        
		  = local1.
		  = local1.
		this. = constant10
		  = local1.
		this._Callbacks = 
		  = local1.
		this._Callbacks.OnClientDisconnected = constant10
		  = local1.
		this._TransportLayer = 
		this._HailMessageBuffer = constant10
		return this
		il2cppMethodInfo += il2cppMethodInfo
		this += constant5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	Stunlock.Network.SimulationData get_SimulatedLatency()
		ulong local1 = 0

		if (local1 < local2)
		    local1 += local1
		    local1 += 1
		endif
        
		this. = 
		return this
		il2cppMethodInfo += il2cppMethodInfo
		this += constant5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)
		Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		ulong local3 = 0

		if (local3 < local4)
		    local3 += local3
		    local3 += 1
		endif
        
		return
		 += constant9
		 += 360
		 += constant5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	Stunlock.Network.ClientTransportStats GetNetworkData()
		Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2
		    local2 += 1
		endif
        

		Stunlock.Network.ClientConnectData connectionData = _TransportLayer.ConnectionData
		return connectionData
		 += IClientTransportLayer
		connectionData += constant5
		  = connectionData.

		Stunlock.Network.ClientConnectData connectionData2 = _TransportLayer.ConnectionData
		return connectionData2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void .ctor(Stunlock.Network.ClientNetworkLayerCallbacks callbacks, Stunlock.Network.IClientTransportLayer transportLayer)

		base..ctor()
		Stunlock.Network.ClientDisconnectedDelegate onClientDisconnected = callbacks.OnClientDisconnected
		this._Callbacks = constant12
		this._Callbacks = onClientDisconnected
		this._TransportLayer = transportLayer
		Stunlock.Network.ClientTransportDataReceivedDelegate clientTransportDataReceivedDelegate = new Stunlock.Network.ClientTransportDataReceivedDelegate()
		clientTransportDataReceivedDelegate.method_ptr = OnDataReceived
		clientTransportDataReceivedDelegate.method = OnDataReceived
		clientTransportDataReceivedDelegate.m_target = this
		Stunlock.Network.ClientTransportConnectedDelegate clientTransportConnectedDelegate = new Stunlock.Network.ClientTransportConnectedDelegate()
		clientTransportConnectedDelegate.method_ptr = OnConnect
		clientTransportConnectedDelegate.method = OnConnect
		clientTransportConnectedDelegate.m_target = this
		Stunlock.Network.ClientTransportDisconnectedDelegate clientTransportDisconnectedDelegate = new Stunlock.Network.ClientTransportDisconnectedDelegate()
		clientTransportDisconnectedDelegate.method_ptr = OnDisconnect
		clientTransportDisconnectedDelegate.method = OnDisconnect
		clientTransportDisconnectedDelegate.m_target = this
		Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		ulong local11 = 0

		if (local11 < local12)
		    local11 += local11
		    local11 += 1
		endif
        
		  = local11.
		this._ConnectState = local11

		_TransportLayer..ctor()
		this._HailMessageBuffer = constant12

		_TransportLayer..ctor()
		ulong local21 = 0
		this._LoadingCompleteMessageBuffer = onClientDisconnected

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
            goto INSN_18450BF2C
        endif
		this._LoadingCompleteMessage = local21
		ulong local23 = 0
		System.Int64 local25 = 50
		this._LoadingCompleteMessage = local21

		.Write(local25) //(Byte source)
		return
		local25 += local25
		local23 += 312
		local23 += constant37
		throw new System.NullReferenceException()

		INSN_18450BF2C:
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void OnDataReceived(Stunlock.Network.NetBufferIn& incomingMessage)
		Stunlock.Network.ClientConnectState _ConnectState = this._ConnectState

		if (_ConnectState == 2)

		    System.Byte byte = incomingMessage.ReadByte()

		    if (byte == constant11)
		        Stunlock.Network.ClientLoadingDataDelegate onLoadingDataReceived = this._Callbacks.OnLoadingDataReceived

		        if (onLoadingDataReceived != 0)

		            onLoadingDataReceived.Invoke(incomingMessage) //(NetBufferIn& loadingData)
		        endif
                
		        return
		    endif
            

		    if (byte != constant14)
                goto INSN_18450B576
            endif
		    this._ConnectState = 3
		    Stunlock.Network.ClientConnectedDelegate onClientConnected = this._Callbacks.OnClientConnected

		    if (onClientConnected != 0)

		        onClientConnected.Invoke(incomingMessage) //(NetBufferIn& hailData)
		        return

		        INSN_18450B576:

		        if (byte != constant17)
                    goto INSN_18450B5B5
                endif

		        System.Byte byte2 = incomingMessage.ReadByte()
		        System.Int32 2 = 2

		        System.String string = incomingMessage.ReadString(2) //(Allocator tempAllocator)
		        incomingMessage.m_data = string

		        INSN_18450B5B5:
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.String string2 = System.String.Format()

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        .Disconnect(10) //(ConnectionStatusChangeReason reason)
		        return
		    endif
            

		    if (_ConnectState != 4)
                goto INSN_18450B64C
            endif
		    Stunlock.Network.ClientNetworkLayerCallbacks _Callbacks = this._Callbacks

		    if (_Callbacks != 0)

		        [instruction error - managed method being called is null]
		        return

		        INSN_18450B64C:

		        System.String string3 = System.String.Format("ClientNetworkLayer Got {0} but user ConnectState was: {1}", "OnDataReceived", _ConnectState) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string3) //(Object message)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void OnConnect()
		this._ExtraChangeReason = 0
		Stunlock.Network.ClientConnectState _ConnectState = this._ConnectState

		if (_ConnectState != 1)

		    System.String string = System.String.Format("ClientNetworkLayer Got {0} but user ConnectState was: {1}", "OnConnect", _ConnectState) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		    return
		endif
        
		this._ConnectState = 2
		Stunlock.Network.IClientTransportLayer _TransportLayer2 = this._TransportLayer
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void SendHailMessage()
		Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void SendLoadingComplete()
		Stunlock.Network.ClientConnectState _ConnectState = this._ConnectState

		if (_ConnectState == 3)
		    Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		    this._ConnectState = 4
		    return
		endif
        

		System.String string = System.String.Format("Got {0} but user ConnectState was: {1}", "SendLoadingComplete", _ConnectState) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		Stunlock.Network.IClientTransportLayer _TransportLayer2 = this._TransportLayer
		this._ConnectState = 5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void OnDisconnect(Stunlock.Network.ConnectionStatusChangeReason changeReason, System.String extraData)
		Stunlock.Network.ClientConnectState _ConnectState = this._ConnectState

		if ("ClientNetworkLayer Got {0} but user ConnectState was: {1}" > 4)

		    System.String string = System.String.Format("ClientNetworkLayer Got {0} but user ConnectState was: {1}", "OnDisconnect", "ClientNetworkLayer Got {0} but user ConnectState was: {1}") //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		    return
		endif
        
		Stunlock.Network.ConnectionStatusChangeReason _ExtraChangeReason = this._ExtraChangeReason
		this._ConnectState = 5
		Stunlock.Network.ClientDisconnectedDelegate onClientDisconnected = this._Callbacks.OnClientDisconnected

		if (_ExtraChangeReason != constant24)
            goto INSN_18450B812
        endif

		onClientDisconnected.Invoke(changeReason, extraData) //(ConnectionStatusChangeReason changeReason, String extraData)
		return

		INSN_18450B812:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void Update(System.Double timeNow)
		Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void Shutdown(Stunlock.Network.ConnectionStatusChangeReason reason)
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	Stunlock.Network.StunNetSendResult SendMessage(Stunlock.Network.NetBufferOut& message, System.Boolean reliable)
		Stunlock.Network.ClientConnectState _ConnectState = this._ConnectState

		if (_ConnectState != 4)

		    System.String string = System.String.Format("ClientNetworkLayer Got {0} but user ConnectState was: {1}", "SendMessage", _ConnectState) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ulong local7 = 0
		    return local7
		endif
        
		Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		return _ConnectState
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void Connect(Stunlock.Network.ClientConnectData connectData, Stunlock.Network.NetBufferOut& hailData)
		System.Int32 local3 = hailData.m_bitLength
		local3 += 7
		Unity.Collections.NativeArray`1<System.Byte> local4 = this._HailMessageBuffer
		ulong local5 = 0
		ulong local7 = 0

		Unity.Collections.NativeArray`1.Copy()
		System.Int32 local9 = hailData.m_bitLength
		ulong local10 = 0
		ulong local11 = 0
		Unity.Collections.NativeArray`1<System.Byte> local12 = this._HailMessageBuffer

		System.Boolean local13 = .IsCreated

		if (local13 != False)
		    ulong local14 = 0
		    this._HailMessage = local12
		    this._HailMessage.m_sourceList = local14
		    Unity.Collections.NativeArray`1<System.Byte> local15 = this._HailMessageBuffer

		    if (constant14 != 30)
                goto INSN_18450B177
            endif
		    this._ConnectState = 1
		    Stunlock.Network.IClientTransportLayer local16 = this._TransportLayer

		    if (local11 < local17)
		        local11 += local11
		        local11 += 1
		    endif
            
		    System.Int64 local18 = 6
		    System.Int32 local19 = local15.m_Length
		      = connectData.
		      = connectData.
		    System.UInt64 local22 = connectData.PlatformId
		    System.String local24 = connectData.Password
		    return
		    local16 += local16



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ClientNetworkLayer
	System.Void Disconnect(Stunlock.Network.ConnectionStatusChangeReason reason)
		Stunlock.Network.IClientTransportLayer _TransportLayer = this._TransportLayer
		this._ConnectState = 5
		throw new System.NullReferenceException()


