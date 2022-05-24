Type: ServerNetworkLayer


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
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

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		ulong local3 = 0

		if (local3 < local4)
		    local3 += local3
		    local3 += 1
		endif
        
		return
		 += constant9
		 += 344
		 += constant5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Int32 get_ConnectionsCount()
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2
		    local2 += 1
		endif
        

		Stunlock.Network.SimulationData simulatedLatency = _TransportLayer.SimulatedLatency
		return simulatedLatency
		 += IServerTransportLayer
		simulatedLatency += constant5

		Stunlock.Network.SimulationData simulatedLatency2 = _TransportLayer.SimulatedLatency
		return simulatedLatency2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	Stunlock.Network.ServerTransportStats GetNetworkData()
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2
		    local2 += 1
		endif
        

		Stunlock.Network.SimulationData simulatedLatency = _TransportLayer.SimulatedLatency
		return simulatedLatency
		 += IServerTransportLayer
		simulatedLatency += constant5

		Stunlock.Network.SimulationData simulatedLatency2 = _TransportLayer.SimulatedLatency
		return simulatedLatency2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void GetConnectAddress(Stunlock.Network.ConnectAddress& primary, Stunlock.Network.ConnectAddress& secondary)
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		ulong local4 = 0

		if (local4 < local5)
		    local4 += local4
		    local4 += 1
		endif
        

		Stunlock.Network.SimulationData simulatedLatency = _TransportLayer.SimulatedLatency
		return
		primary += primary
		simulatedLatency += constant5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void .ctor(Stunlock.Network.ServerNetworkLayerCallbacks callbacks, Stunlock.Network.IServerTransportLayer transportLayer)

		base..ctor()
		Stunlock.Network.ServerUserConnectedDelegate onUserConnected = callbacks.OnUserConnected
		this._Callbacks = constant16
		this._Callbacks = onUserConnected
		this._TransportLayer = transportLayer

		..ctor()
		ulong local11 = 0
		ulong local12 = 0
		this._DenyMessageBuffer = onUserConnected

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)
		    this._DenyData = local12
		    System.Int64 local16 = 40
		    this._DenyData = local12

		    .Write(local16) //(Byte source)
		    System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> dictionary = new System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState>()
		    System.Int64 local18 = 128

		    dictionary..ctor(local18) //(Int32 capacity)
		    this._ConnectionIdToUserState = dictionary
		    System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> list = new System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval>()
		    System.Int64 local20 = 128

		    list..ctor(local20) //(Int32 capacity)
		    this._ConnectionsWaitingForApproval = list
		    Stunlock.Network.ServerTransportDataReceivedDelegate serverTransportDataReceivedDelegate = new Stunlock.Network.ServerTransportDataReceivedDelegate()
		    serverTransportDataReceivedDelegate.method_ptr = OnDataReceived
		    serverTransportDataReceivedDelegate.method = OnDataReceived
		    serverTransportDataReceivedDelegate.m_target = this
		    Stunlock.Network.ServerTransportUserConnectedDelegate serverTransportUserConnectedDelegate = new Stunlock.Network.ServerTransportUserConnectedDelegate()
		    serverTransportUserConnectedDelegate.method_ptr = OnUserConnected
		    serverTransportUserConnectedDelegate.method = OnUserConnected
		    serverTransportUserConnectedDelegate.m_target = this
		    Stunlock.Network.ServerTransportUserDisconnectedDelegate serverTransportUserDisconnectedDelegate = new Stunlock.Network.ServerTransportUserDisconnectedDelegate()
		    serverTransportUserDisconnectedDelegate.method_ptr = OnUserDisconnected
		    serverTransportUserDisconnectedDelegate.method = OnUserDisconnected
		    serverTransportUserDisconnectedDelegate.m_target = this
		    Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer

		    if (local11 < local25)
		        local11 += local11
		        local11 += 1
		    endif
            
		      = serverTransportUserDisconnectedDelegate.
		    return
		    _TransportLayer += _TransportLayer
		    serverTransportUserDisconnectedDelegate += constant41
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void SetLoadingState(System.Boolean finished, Stunlock.Network.NetBufferOut& data)
		this._IsLoadingFinished = finished
		this._LoadingData = constant1
		Unity.Collections.NativeList`1<System.Byte> m_sourceList = data.m_sourceList
		this._LoadingData.m_sourceList = m_sourceList
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void Update(System.Double timeNow)
		System.Boolean _IsLoadingFinished = this._IsLoadingFinished

		if (_IsLoadingFinished == False)

		    if (_IsLoadingFinished <= False)
                goto INSN_185E57CA4
            endif
		    System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval = this._ConnectionsWaitingForApproval
		    ulong local4 = 0

		    while (local4 < )
		        ulong local5 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _ConnectionsWaitingForApproval._items
		        T t = _items[local4]
		        Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		        System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval2 = this._ConnectionsWaitingForApproval
		        local4 += 1
		        local4 += 32
		    endwhile
            
		    goto INSN_185E57CA4
            

		    if (this._PreviousIsLoadingFinished == _ConnectionsWaitingForApproval2)
                goto INSN_185E57CA4
            endif

		    this.ApproveWaitingClients()
		    System.Boolean _IsLoadingFinished2 = this._IsLoadingFinished
		    this._PreviousIsLoadingFinished = _IsLoadingFinished2

		    INSN_185E57CA4:
		    Stunlock.Network.IServerTransportLayer _TransportLayer2 = this._TransportLayer
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void ApproveWaitingClients()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval = this._ConnectionsWaitingForApproval
		System.Int32 _size = _ConnectionsWaitingForApproval._size

		if (local2 < _size)
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval2 = this._ConnectionsWaitingForApproval
		    T[] _items = _ConnectionsWaitingForApproval._items
		     local8 = _items[local2]
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = _ConnectionsWaitingForApproval2._items
		     local11 = _items2[local2]
		     local12 = _items2[local2]
		    System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState

		    System.Boolean boolean = _ConnectionIdToUserState.TryGetValue()

		    if (boolean != False)
		        System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState2 = this._ConnectionIdToUserState

		        _ConnectionIdToUserState2.set_Item()
		        Stunlock.Network.ServerConnectionApproval onConnectionApproval = this._Callbacks.OnConnectionApproval

		        if (onConnectionApproval != 0)

		            onConnectionApproval.Invoke()
		        endif
                

		        UnityEngine.Debug.LogException(local2) //(Exception exception)
		    endif
            
		    local2 += 1
		endif
        

		while (local2 < )
		    ulong local25 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items3 = _ConnectionsWaitingForApproval._items
		    T t = _items3[local2]
		    throw new System.MissingMethodException()
		    local2 += 1
		    local2 += 32
		    System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval3 = this._ConnectionsWaitingForApproval
		endwhile
        

		_ConnectionsWaitingForApproval3.Clear()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void OnDataReceived(Stunlock.Network.NetBufferIn& incomingMessage, Stunlock.Network.NetConnectionId netConnectionId)
		. = 18446744073709551614
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local3) //(TKey key, TValue& value)
		System.Int32 -1 = 4294967295

		if (-1 != 0)

		    if (-1 != 0)

		        if (-1 != 0)

		            if (-1 != 0)

		                if (-1 == 1)
		                    Stunlock.Network.ServerNetworkLayerCallbacks _Callbacks = this._Callbacks

		                    if (_Callbacks != 0)

		                        [instruction error - managed method being called is null]
		                    endif
                            

		                    UnityEngine.Debug.LogException()
		                else

		                    System.Byte byte = incomingMessage.ReadByte()

		                    if (byte == constant35)
		                        System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState2 = this._ConnectionIdToUserState

		                        _ConnectionIdToUserState2.set_Item()
		                        Stunlock.Network.ServerUserConnectedDelegate onUserConnected = this._Callbacks.OnUserConnected

		                        if (onUserConnected != 0)

		                            onUserConnected.Invoke(netConnectionId) //(NetConnectionId netConnectionId)
		                        endif
                                

		                        UnityEngine.Debug.LogException()
		                    else
		                        //UNKNOWN CLASS OFFSET READ HERE

		                        System.String string = System.String.Format()

		                        UnityEngine.Debug.LogError(string) //(Object message)
		                        Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		                    else

		                        System.String string2 = System.String.Format("ServerNetworkLayer Got {0} for {1} response but user ConnectState was: {2}", "OnDataReceived", netConnectionId, local20) //(String format, Object arg0, Object arg1, Object arg2)

		                        UnityEngine.Debug.LogError(string2) //(Object message)
		                        Stunlock.Network.IServerTransportLayer _TransportLayer2 = this._TransportLayer
		                        return
		                    endif
                            

		                    System.Byte byte2 = incomingMessage.ReadByte()

		                    if (byte2 == constant72)
		                        System.Int32 m_bitLength = incomingMessage.m_bitLength
		                        m_bitLength += 7
		                        System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState3 = this._ConnectionIdToUserState

		                        if (this._IsLoadingFinished == False)

		                            _ConnectionIdToUserState3.set_Item()

		                            ..ctor()
		                            System.Int32 m_bitLength2 = incomingMessage.m_bitLength
		                            m_bitLength2 += 7

		                            Unity.Collections.NativeArray`1.Copy()
		                            System.Int32 m_bitLength3 = incomingMessage.m_bitLength
		                            System.Int32 m_readPosition = incomingMessage.m_readPosition
		                            System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval = this._ConnectionsWaitingForApproval

		                            _ConnectionsWaitingForApproval.Add()
		                        endif
                                

		                        _ConnectionIdToUserState3.set_Item()
		                        Stunlock.Network.ServerConnectionApproval onConnectionApproval = this._Callbacks.OnConnectionApproval

		                        if (onConnectionApproval == 0)
                                    goto INSN_185E56FDD
                                endif

		                        onConnectionApproval.Invoke(incomingMessage, netConnectionId) //(NetBufferIn& incomingMessage, NetConnectionId netConnectionId)

		                        INSN_185E56FDD:

		                        UnityEngine.Debug.LogException()
		                    endif
                            
		                    System.Int64 local48 = 9
		                    //UNKNOWN CLASS OFFSET READ HERE
		                    System.Int32 m_bitLength4 = incomingMessage.m_bitLength
		                    m_bitLength4 += 7

		                    System.String string3 = System.String.Format("Server Received Invalid Client hailData from {0}. Type: {1} LengthBytes: {2}", netConnectionId, local51, local51) //(String format, Object arg0, Object arg1, Object arg2)

		                    UnityEngine.Debug.LogError(string3) //(Object message)
		                    Stunlock.Network.IServerTransportLayer _TransportLayer3 = this._TransportLayer
		                else
		                    //UNKNOWN CLASS OFFSET READ HERE

		                    System.String string4 = System.String.Format()

		                    UnityEngine.Debug.LogError(string4) //(Object message)
		                    Stunlock.Network.IServerTransportLayer _TransportLayer4 = this._TransportLayer
		                endif
                        
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void OnUserConnected(Stunlock.Network.NetConnectionId netConnectionId)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState
		ulong local3 = 0

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local3) //(TKey key, TValue& value)

		if (local3 != 0)

		    System.String string = System.String.Format("ServerNetworkLayer Got {0} for {1} but user ConnectState was: {2}", "OnUserConnected", netConnectionId, local5) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		    return
		endif
        
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState2 = this._ConnectionIdToUserState

		_ConnectionIdToUserState2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void OnUserDisconnected(Stunlock.Network.ConnectionStatusChangeReason changeReason, Stunlock.Network.NetConnectionId netConnectionId, System.String extraData)
		. = 18446744073709551614
		ulong local4 = 0
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local4) //(TKey key, TValue& value)
		System.Int32 -1 = 4294967295

		if (-1 > 1)
		    System.Int32 -3 = 4294967293

		    if (-3 > 3)
		        ulong local8 = 0

		        System.String string = System.String.Format("ServerNetworkLayer Got {0} for {1} but user ConnectState was: {2}", "OnUserDisconnected", netConnectionId, local7) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    else
		        Stunlock.Network.ServerUserDisconnectedDelegate onUserDisconnected = this._Callbacks.OnUserDisconnected
		        ulong local12 = 0

		        if (onUserDisconnected != 0)

		            onUserDisconnected.Invoke(netConnectionId, changeReason, extraData) //(NetConnectionId netConnectionId, ConnectionStatusChangeReason changeReason, String extraData)
		        endif
                

		        UnityEngine.Debug.LogException()
		    endif
            
		    ulong local14 = 0
		endif
        
		System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval = this._ConnectionsWaitingForApproval

		while (local14 < )
		    ulong local16 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _ConnectionsWaitingForApproval._items
		    T t = _items[local14]

		    [instruction error - managed method being called is null]

		    if (constant42 == 0)
		        local14 += 1
		        local14 += 32
		        System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval2 = this._ConnectionsWaitingForApproval
		    endwhile
            
		    goto INSN_185E57684
            
		    System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval3 = this._ConnectionsWaitingForApproval
		    ulong local21 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    local14 += 1
		    T[] _items2 = _ConnectionsWaitingForApproval3._items
		     local23 = _items2[local14]
		     local24 = _items2[local14]
		    throw new System.MissingMethodException()
		    System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval4 = this._ConnectionsWaitingForApproval

		    _ConnectionsWaitingForApproval4.RemoveAt(local14) //(Int32 index)

		    INSN_185E57684:
		    System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState2 = this._ConnectionIdToUserState

		    System.Boolean boolean2 = _ConnectionIdToUserState2.Remove(netConnectionId) //(TKey key)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	Stunlock.Network.StunNetSendResult SendMessage(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.NetBufferOut& message, System.Boolean reliable)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState
		ulong local5 = 0

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local5) //(TKey key, TValue& value)

		if (local5 != 5)

		    System.String string = System.String.Format("ServerNetworkLayer Got {0} for {1} but user ConnectState was: {2}", "SendMessage", netConnectionId, local7) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ulong local11 = 0
		    return local11
		endif
        
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void Shutdown(Stunlock.Network.ConnectionStatusChangeReason reason)
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval = this._ConnectionsWaitingForApproval

		while (local3 < )
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _ConnectionsWaitingForApproval._items
		    T t = _items[local3]
		    throw new System.MissingMethodException()
		    System.Collections.Generic.List`1<Stunlock.Network.ServerNetworkLayer/ConnectionWaitingForApproval> _ConnectionsWaitingForApproval2 = this._ConnectionsWaitingForApproval
		    local3 += 1
		    local3 += 32
		endwhile
        

		_ConnectionsWaitingForApproval2.Clear()
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void Approve(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.NetBufferOut& hailData)
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local3) //(TKey key, TValue& value)

		if (local3 != 3)

		    System.String string = System.String.Format("ServerNetworkLayer Got {0} for {1} but user ConnectState was: {2}", "Approve", netConnectionId, local6) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState2 = this._ConnectionIdToUserState

		_ConnectionIdToUserState2.set_Item()
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		return

		System.String string2 = System.String.Format()

		UnityEngine.Debug.LogError(string2) //(Object message)

		this.Deny()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void SendHailData(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.NetBufferOut& hailData)
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void SendDenyData(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.NetBufferOut& denyData)
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void SendLoadingSync(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.NetBufferOut& loadingData)
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void Deny(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.ConnectionStatusChangeReason reason, System.String extraMessage)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState
		ulong local5 = 0

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local5) //(TKey key, TValue& value)

		if (local5 != 3)

		    System.String string = System.String.Format("ServerNetworkLayer Got {0} for {1} but user ConnectState was: {2}", "Deny", netConnectionId, local7) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		this._DenyData.m_bitLength = 8

		.Write()
		System.Int32 2 = 2

		.Write(extraMessage, 2) //(String source, Allocator tempAllocator)
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState2 = this._ConnectionIdToUserState

		_ConnectionIdToUserState2.set_Item()
		Stunlock.Network.IServerTransportLayer _TransportLayer2 = this._TransportLayer
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Void Disconnect(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.ConnectionStatusChangeReason reason, System.String extraMessage)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState
		ulong local5 = 0

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local5) //(TKey key, TValue& value)
		System.Int32 -4 = 4294967292

		if (-4 > 1)

		    System.String string = System.String.Format("ServerNetworkLayer Got {0} for {1} but user ConnectState was: {2}", "Disconnect", netConnectionId, local7) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState2 = this._ConnectionIdToUserState

		_ConnectionIdToUserState2.set_Item()
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Single GetLatency(Stunlock.Network.NetConnectionId netConnectionId)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState
		ulong local3 = 0

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local3) //(TKey key, TValue& value)

		if (local3 != 5)
		    ulong local6 = 0

		    System.String string = System.String.Format("ServerNetworkLayer Got {0} for {1} but user ConnectState was: {2}", "GetLatency", netConnectionId, local5) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ulong local9 = 0
		    return local9
		endif
        
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		ulong local11 = 0

		if (local11 >= local12)
            goto INSN_185E567B7
        endif
		local11 += local11
		local11 += 1

		INSN_185E567B7:
		  = local11.
		return 
		netConnectionId += netConnectionId
		local11 += 472
		local11 += constant24
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ServerNetworkLayer
	System.Boolean IsConnected(Stunlock.Network.NetConnectionId netConnectionId)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,Stunlock.Network.ServerNetworkLayer/UserState> _ConnectionIdToUserState = this._ConnectionIdToUserState
		ulong local3 = 0

		System.Boolean boolean = _ConnectionIdToUserState.TryGetValue(netConnectionId, local3) //(TKey key, TValue& value)

		if (local3 != 5)
		    ulong local6 = 0

		    System.String string = System.String.Format("ServerNetworkLayer Got {0} for {1} but user ConnectState was: {2}", "IsConnected", netConnectionId, local5) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ulong local9 = 0
		    return local9
		endif
        
		Stunlock.Network.IServerTransportLayer _TransportLayer = this._TransportLayer
		ulong local11 = 0

		if (local11 >= local12)
            goto INSN_185E56A17
        endif
		local11 += local11
		local11 += 1

		INSN_185E56A17:
		  = local11.
		return local11
		netConnectionId += netConnectionId
		local11 += 488
		local11 += constant24
		throw new System.NullReferenceException()


