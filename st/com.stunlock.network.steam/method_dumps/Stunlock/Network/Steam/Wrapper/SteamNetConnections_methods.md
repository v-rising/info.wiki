Type: SteamNetConnections


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void Initialize(Stunlock.Network.Steam.Wrapper.SteamNetConnections/BufferConfig bufferConfig, System.Boolean manualUpdating, System.Boolean pollClientUpdates, System.Boolean pollServerUpdates)
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._PollClientUpdates = pollClientUpdates
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._PollServerUpdates = pollServerUpdates
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ManualUpdating = manualUpdating
		System.Collections.Generic.Queue`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> queue = new System.Collections.Generic.Queue`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>()

		queue..ctor()
		 += 24
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = queue
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> queue2 = new System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>()

		queue2..ctor()
		 += 32
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = queue2
		System.Int32 estimatedActiveConnectionCount = bufferConfig.EstimatedActiveConnectionCount
		ulong local8 = 0
		estimatedActiveConnectionCount += 35

		if (estimatedActiveConnectionCount > 0)
		    System.Int32 estimatedActiveConnectionCount2 = bufferConfig.EstimatedActiveConnectionCount
		    estimatedActiveConnectionCount2 += 35
		    System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _CachedQueues = Stunlock.Network.Steam.Wrapper.SteamNetConnections._CachedQueues
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> concurrentQueueCore = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>()

		    concurrentQueueCore..ctor()

		    _CachedQueues.Enqueue(concurrentQueueCore) //(T item)
		    local8 += 1
		endif
        
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> concurrentDictionary = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>()

		concurrentDictionary..ctor()
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = concurrentDictionary
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> concurrentDictionary2 = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>()

		concurrentDictionary2..ctor()
		 += 8
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = concurrentDictionary2
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Steamworks.SteamNetConnectionStatusChangedCallback_t> concurrentDictionary3 = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Steamworks.SteamNetConnectionStatusChangedCallback_t>()

		concurrentDictionary3..ctor()
		 += 16
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = concurrentDictionary3
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus> dictionary = new System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus>()
		System.Int32 estimatedActiveConnectionCount3 = bufferConfig.EstimatedActiveConnectionCount

		dictionary..ctor(estimatedActiveConnectionCount3) //(Int32 capacity)
		 += 48
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = dictionary
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus> dictionary2 = new System.Collections.Generic.Dictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus>()

		dictionary2..ctor()
		 += 40
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = dictionary2
		System.Collections.Generic.List`1<Steamworks.HSteamListenSocket> list = new System.Collections.Generic.List`1<Steamworks.HSteamListenSocket>()

		list..ctor()
		 += 56
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = list
		System.Collections.Generic.List`1<Steamworks.HSteamNetConnection> list2 = new System.Collections.Generic.List`1<Steamworks.HSteamNetConnection>()
		System.Int32 estimatedActiveConnectionCount4 = bufferConfig.EstimatedActiveConnectionCount

		list2..ctor(estimatedActiveConnectionCount4) //(Int32 capacity)
		 += 64
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = list2
		System.Threading.ThreadStart threadStart = new System.Threading.ThreadStart()
		ulong local25 = 0

		threadStart..ctor(local25, {'PollingThread' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Threading.Thread thread = new System.Threading.Thread()

		thread..ctor(threadStart) //(ThreadStart start)
		 += 80
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = thread
		System.Threading.Thread _PollingThread = Stunlock.Network.Steam.Wrapper.SteamNetConnections._PollingThread

		_PollingThread.Start()
		Steamworks.Callback`1/DispatchDelegate<Steamworks.SteamNetConnectionStatusChangedCallback_t> dispatchDelegate = new Steamworks.Callback`1/DispatchDelegate<Steamworks.SteamNetConnectionStatusChangedCallback_t>()
		ulong local31 = 0

		dispatchDelegate..ctor(local31, {'NewNetworkConnectionCallback' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Steamworks.Callback`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> callback = Steamworks.Callback`1.Create(dispatchDelegate) //(DispatchDelegate func)
		 += 104
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = callback
		Steamworks.Callback`1/DispatchDelegate<Steamworks.SteamNetConnectionStatusChangedCallback_t> dispatchDelegate2 = new Steamworks.Callback`1/DispatchDelegate<Steamworks.SteamNetConnectionStatusChangedCallback_t>()
		ulong local34 = 0

		dispatchDelegate2..ctor(local34, {'NewNetworkConnectionCallback' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Steamworks.Callback`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> callback2 = Steamworks.Callback`1.CreateGameServer(dispatchDelegate2) //(DispatchDelegate func)
		 += 96
		Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates = callback2
		. = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void PollingThread()
		ulong local2 = 0

		Stunlock.Network.Steam.Wrapper.SteamNetConnections.DoUpdate()
		System.Int32 10 = 10

		System.Threading.Thread.Sleep(10) //(Int32 millisecondsTimeout)
		. = 0

		if (local4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void Shutdown()
		. = 0
		Steamworks.Callback`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> _ClientConnectionStatusChangedCallback = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionStatusChangedCallback

		_ClientConnectionStatusChangedCallback.Dispose()
		Steamworks.Callback`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> _ServerConnectionStatusChangedCallback = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ServerConnectionStatusChangedCallback

		_ServerConnectionStatusChangedCallback.Dispose()
		. = 1
		System.Threading.Thread _PollingThread = Stunlock.Network.Steam.Wrapper.SteamNetConnections._PollingThread

		System.Boolean isAlive = _PollingThread.IsAlive

		if (isAlive != False)
		    ulong local6 = 0

		    System.Threading.Thread.Sleep(local6) //(Int32 millisecondsTimeout)
		    System.Threading.Thread _PollingThread2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections._PollingThread
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void NewNetworkConnectionCallback(Steamworks.SteamNetConnectionStatusChangedCallback_t connectionUpdate)
		ulong local2 = 0
		System.Collections.Generic.Queue`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> _NewUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._NewUpdates

		System.Threading.Monitor.Enter(_NewUpdates, local2) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.Queue`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> _NewUpdates2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections._NewUpdates
		  = connectionUpdate.
		Steamworks.HSteamListenSocket m_hListenSocket = connectionUpdate.m_info.m_hListenSocket
		System.UInt16 m_port = connectionUpdate.m_info.m_addrRemote.m_port
		Steamworks.SteamNetworkingPOPID m_idPOPRelay = connectionUpdate.m_info.m_idPOPRelay
		System.Byte[] m_szEndDebug_ = connectionUpdate.m_info.m_szEndDebug_
		System.Int32 m_nFlags = connectionUpdate.m_info.m_nFlags

		_NewUpdates2.Enqueue()

		if ( != 0)

		    System.Threading.Monitor.Exit(_NewUpdates) //(Object obj)
		endif
        

		if (constant14 != 0)
            goto INSN_184472983
        endif
		return
		throw new System.NullReferenceException()

		INSN_184472983:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void Update()
		ulong local0 = 0

		Stunlock.Network.Steam.Wrapper.SteamNetConnections.DoUpdate()
		return

		UnityEngine.Debug.LogError("SteamNetworking - SteamNetConnections.Update: Trying to update when it's initialized as automatically updated. Preventing.") //(Object message)
		return
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void DoUpdate()
		System.Int32 120 = 120
		ulong local2 = 0
		ulong local3 = 0

		Stunlock.Network.Steam.Wrapper.SteamNetConnections.CleanUpInactiveSockets()
		ulong local4 = 0

		Stunlock.Network.Steam.Wrapper.SteamNetConnections.CleanupInactiveClients()
		System.Collections.Generic.Queue`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> _NewUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._NewUpdates

		System.Threading.Monitor.Enter(_NewUpdates, local2) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.Queue`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> _NewUpdates2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections._NewUpdates

		System.Boolean boolean = Stunlock.Network.Steam.Wrapper.Extras.QueueExtensions.TryDequeue<Steamworks.SteamNetConnectionStatusChangedCallback_t>()

		if (boolean == False)
		else

		    Stunlock.Network.Steam.Wrapper.SteamNetConnections.HandleNewUpdate()
		endif
        

		if ( == 0)
            goto INSN_184471695
        endif

		System.Threading.Monitor.Exit(_NewUpdates) //(Object obj)

		INSN_184471695:

		if (constant26 != 0)
            goto INSN_1844716AB
        endif
		return

		INSN_1844716AB:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void HandleNewUpdate(Steamworks.SteamNetConnectionStatusChangedCallback_t connectionUpdate)
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 120 = 120
		ulong local4 = 0
		  = connectionUpdate.
		System.Byte[] m_szEndDebug_ = connectionUpdate.m_info.m_szEndDebug_
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _CachedQueues = Stunlock.Network.Steam.Wrapper.SteamNetConnections._CachedQueues

		System.Boolean boolean = Stunlock.Network.Steam.Wrapper.Extras.QueueExtensions.TryDequeue<Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>(_CachedQueues, local2) //(Queue`1 queue, T& value)

		if (boolean == False)
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> concurrentQueueCore = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>()

		    concurrentQueueCore..ctor()

		    UnityEngine.Debug.LogWarning("SteamNetworking - SteamNetConnections.ConnectionUpdate: Was forced to instantiate additional ConcurrentQueue for Steam Connections. Should increase buffer size.") //(Object message)
		endif
        
		ulong local15 = 0
		Steamworks.HSteamListenSocket invalid = Steamworks.HSteamListenSocket.Invalid

		[instruction error - managed method being called is null]

		if (constant47 != 0)
            goto INSN_184471B80
        endif
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _SocketConnectionUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._SocketConnectionUpdates

		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> orAdd = _SocketConnectionUpdates.GetOrAdd(invalid, local15) //(TKey key, TValue value)
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus> _SocketStatuses = Stunlock.Network.Steam.Wrapper.SteamNetConnections._SocketStatuses

		System.Boolean boolean2 = _SocketStatuses.TryGetValue()

		if (boolean2 != False)
            goto INSN_184471A23
        endif
		ulong local21 = 0

		INSN_184471A23:
		ulong local22 = 0

		System.DateTime utcNow = System.DateTime.UtcNow
		  = connectionUpdate.
		System.Int32 m_nFlags = connectionUpdate.m_info.m_nFlags

		if (utcNow == 1)
            goto INSN_184471B33
        endif
		  = connectionUpdate.
		System.Int32 m_nFlags2 = connectionUpdate.m_info.m_nFlags

		if (utcNow != 0)
            goto INSN_184471B37
        endif

		[instruction error - managed method being called is null]

		System.String string = System.String.Concat("SteamNetworking - SteamNetConnections.ConnectionUpdate: Socket ", local21, " reached a negative connection count. This shouldn't happen.") //(String str0, String str1, String str2)
		ulong local39 = 0

		Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error(string) //(String message)

		INSN_184471B33:

		INSN_184471B37:
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus> _SocketStatuses2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections._SocketStatuses

		_SocketStatuses2.set_Item(local39, local21) //(TKey key, TValue value)

		INSN_184471B80:

		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t> orAdd2 = .GetOrAdd()
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus> _ClientStatuses = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientStatuses

		System.Boolean boolean3 = _ClientStatuses.TryGetValue()

		if (boolean3 != False)
            goto INSN_184471C03
        endif
		ulong local44 = 0

		INSN_184471C03:
		ulong local46 = 0

		System.DateTime utcNow2 = System.DateTime.UtcNow
		  = connectionUpdate.
		System.Int32 m_nFlags3 = connectionUpdate.m_info.m_nFlags

		if (utcNow2 == 1)
            goto INSN_184471CCB
        endif
		  = connectionUpdate.
		System.Byte[] m_szEndDebug_2 = connectionUpdate.m_info.m_szEndDebug_
		System.Int32 m_nFlags4 = connectionUpdate.m_info.m_nFlags

		if (utcNow2 != 0)
            goto INSN_184471CCF
        endif

		INSN_184471CCB:

		INSN_184471CCF:
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus> _ClientStatuses2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientStatuses

		_ClientStatuses2.set_Item()

		if (orAdd2 == local6)
            goto INSN_184471D44
        endif
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _CachedQueues2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections._CachedQueues

		_CachedQueues2.Enqueue()

		INSN_184471D44:
		System.Int64 local62 = 6
		System.String[] local63 = new System.String[6]

		if ("SteamNetworking - SteamNetConnections.ConnectionUpdate: " == 0)
            goto INSN_184471D8C
        endif

		if ("SteamNetworking - SteamNetConnections.ConnectionUpdate: " == 0)
            goto INSN_1844720F9
        endif

		INSN_184471D8C:
		local63[0] = "SteamNetworking - SteamNetConnections.ConnectionUpdate: "
		local64 = m_info.m_eState

		System.String string2 = local64.ToString()
		local66 = local64
		connectionUpdate.m_info.m_eState = local66

		if (string2 == 0)
            goto INSN_184471E03
        endif

		if (constant113 == 0)
            goto INSN_184472119
        endif

		INSN_184471E03:
		local63[1] = string2

		if (", " == 0)
            goto INSN_184471E48
        endif

		if (", " == 0)
            goto INSN_184472139
        endif

		INSN_184471E48:
		local63[2] = ", "

		[instruction error - managed method being called is null]

		if (", " == 0)
            goto INSN_184471E96
        endif

		if (", " == 0)
            goto INSN_184472159
        endif

		INSN_184471E96:
		local63[3] = ", "

		if (", " == 0)
            goto INSN_184471EDB
        endif

		if (", " == 0)
            goto INSN_184472179
        endif

		INSN_184471EDB:
		local63[4] = ", "

		[instruction error - managed method being called is null]

		if (", " == 0)
            goto INSN_184471F29
        endif

		if (", " == 0)
            goto INSN_184472199
        endif

		INSN_184471F29:
		local63[5] = ", "

		System.String string3 = System.String.Concat(local63) //(String[] values)

		UnityEngine.Debug.Log(string3) //(Object message)
		  = connectionUpdate.
		System.Int32 m_nFlags5 = connectionUpdate.m_info.m_nFlags
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Steamworks.SteamNetConnectionStatusChangedCallback_t> _MostRecentUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._MostRecentUpdates

		if (Debug == 0)
            goto INSN_184472053
        endif
		  = connectionUpdate.
		System.Byte[] m_szEndDebug_3 = connectionUpdate.m_info.m_szEndDebug_

		_MostRecentUpdates.set_Item()

		INSN_184472053:

		System.Boolean boolean4 = _MostRecentUpdates.TryRemove()
		  = connectionUpdate.

		orAdd2.Enqueue()
		return
		throw new System.NullReferenceException()

		INSN_1844720F9:

		INSN_184472119:

		INSN_184472139:

		INSN_184472159:

		INSN_184472179:

		INSN_184472199:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void CleanUpInactiveSockets()
		System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus,System.Boolean> <>9__29_0 = Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9__29_0

		if (<>9__29_0 == 0)
		    Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c <>c = Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9
		    System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus,System.Boolean> func = new System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus,System.Boolean>()

		    func..ctor(<>c, {'<CleanUpInactiveSockets>b__29_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9 = func
		endif
        
		System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus,System.DateTime> <>9__29_1 = Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9__29_1

		if (<>9__29_1 != 0)
            goto INSN_18447128D
        endif
		Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c <>c2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9
		System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus,System.DateTime> func2 = new System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus,System.DateTime>()

		func2..ctor(<>c2, {'<CleanUpInactiveSockets>b__29_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9 = func2

		INSN_18447128D:
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _SocketConnectionUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._SocketConnectionUpdates
		System.Collections.Generic.List`1<Steamworks.HSteamListenSocket> _TempSocketsToRemoveList = Stunlock.Network.Steam.Wrapper.SteamNetConnections._TempSocketsToRemoveList
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus> _SocketStatuses = Stunlock.Network.Steam.Wrapper.SteamNetConnections._SocketStatuses

		Stunlock.Network.Steam.Wrapper.SteamNetConnections.CleanupInactiveData<Steamworks.HSteamListenSocket, Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus>(<>9__29_0, func2, _SocketStatuses, _TempSocketsToRemoveList, _SocketConnectionUpdates) //(Func`2 isActive, Func`2 lastUpdated, Dictionary`2 statuses, List`1 tempRemoveList, ConcurrentDictionary`2 connectionUpdateDictionary)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void CleanupInactiveClients()
		System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus,System.Boolean> <>9__30_0 = Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9__30_0

		if (<>9__30_0 == 0)
		    Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c <>c = Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9
		    System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus,System.Boolean> func = new System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus,System.Boolean>()

		    func..ctor(<>c, {'<CleanupInactiveClients>b__30_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 24
		    Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9 = func
		endif
        
		System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus,System.DateTime> <>9__30_1 = Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9__30_1

		if (<>9__30_1 != 0)
            goto INSN_1844714AD
        endif
		Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c <>c2 = Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9
		System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus,System.DateTime> func2 = new System.Func`2<Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus,System.DateTime>()

		func2..ctor(<>c2, {'<CleanupInactiveClients>b__30_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 32
		Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c.<>9 = func2

		INSN_1844714AD:
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _ClientConnectionUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates
		System.Collections.Generic.List`1<Steamworks.HSteamNetConnection> _TempConnectionsToRemoveList = Stunlock.Network.Steam.Wrapper.SteamNetConnections._TempConnectionsToRemoveList
		System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus> _ClientStatuses = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientStatuses

		Stunlock.Network.Steam.Wrapper.SteamNetConnections.CleanupInactiveData<Steamworks.HSteamNetConnection, Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus>(<>9__30_0, func2, _ClientStatuses, _TempConnectionsToRemoveList, _ClientConnectionUpdates) //(Func`2 isActive, Func`2 lastUpdated, Dictionary`2 statuses, List`1 tempRemoveList, ConcurrentDictionary`2 connectionUpdateDictionary)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Void CleanupInactiveData(System.Func`2<TValue,System.Boolean> isActive, System.Func`2<TValue,System.DateTime> lastUpdated, System.Collections.Generic.Dictionary`2<TKey,TValue> statuses, System.Collections.Generic.List`1<TKey> tempRemoveList, Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<TKey,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> connectionUpdateDictionary)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 120 = 120
		ulong local8 = 0
		  = local8.
		  = local8.
		  = local8.
		  = local8.

		[instruction error - managed method being called is null]

		if (local8 != 0)
		      = local8.

		    if (local8 == 0)
		          = local8.

		        System.DateTime dateTime = .AddSeconds()
		        ulong local14 = 0

		        System.DateTime utcNow = System.DateTime.UtcNow

		        System.Boolean boolean = System.DateTime.op_GreaterThan(dateTime, utcNow) //(DateTime t1, DateTime t2)

		        if (boolean != False)
		              = boolean.

		            if (boolean == False)
                        goto INSN_183727982
                    endif

		            System.Boolean boolean2 = local6.TryDequeue()

		            if (boolean2 != False)
                        goto INSN_183727930
                    endif
		            System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _CachedQueues = Stunlock.Network.Steam.Wrapper.SteamNetConnections._CachedQueues

		            _CachedQueues.Enqueue(local6) //(T item)

		            INSN_183727982:
		        endif
                
		        local6 += 1
		        ulong local21 = 0
		          = local6.

		        if ( != 1)
                    goto INSN_183727A04
                endif

		        INSN_183727A04:
		          = lastUpdated.

		        if (local21 >= tempRemoveList)
                    goto INSN_183727A47
                endif
		          = lastUpdated.
		        local21 += local21

		        if (constant51 == IDisposable)
                    goto INSN_183727A71
                endif
		        local21 += 1

		        INSN_183727A47:
		          = local21.

		        if (local6 != 0)
                    goto INSN_183727BEE
                endif

		        INSN_183727A71:
		         += IDisposable
		        local21 += 312
		        local21 += lastUpdated

		        if (local6 == 0)
                    goto INSN_183727A9D
                endif
		        System.Int32 -1 = 4294967295

		        INSN_183727A9D:

		        [instruction error - managed method being called is null]

		        if (-1 == 0)
                    goto INSN_183727B08
                endif

		        INSN_183727B08:
		        ulong local25 = 0

		        if (local25 >= local8)
                    goto INSN_183727B76
                endif
		        local25 += local25

		        if (constant67 == IDisposable)
                    goto INSN_183727B9C
                endif
		        local25 += 1

		        INSN_183727B76:
		          = local25.

		        if (lastUpdated != 0)
                    goto INSN_183727BFF
                endif

		        INSN_183727B9C:
		         += constant69
		        local25 += 312
		        local25 += -1
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_183727BEE:
		        throw new System.NullReferenceException()

		        INSN_183727BFF:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Boolean TryGetClientConnectionUpdate(Steamworks.HSteamNetConnection connectionId, Steamworks.SteamNetConnectionStatusChangedCallback_t& clientConnectionUpdate)
		System.UInt32 local2 = connectionId.m_HSteamNetConnection
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _ClientConnectionUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._ClientConnectionUpdates

		System.Boolean boolean = Stunlock.Network.Steam.Wrapper.SteamNetConnections.TryGetConnectionUpdate<Steamworks.HSteamNetConnection>()
		return boolean



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Boolean TryGetSocketConnectionUpdate(Steamworks.HSteamListenSocket socketId, Steamworks.SteamNetConnectionStatusChangedCallback_t& socketConnectionUpdate)
		System.UInt32 local2 = socketId.m_HSteamListenSocket
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> _SocketConnectionUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._SocketConnectionUpdates

		System.Boolean boolean = Stunlock.Network.Steam.Wrapper.SteamNetConnections.TryGetConnectionUpdate<Steamworks.HSteamListenSocket>()
		return boolean



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Boolean TryGetConnectionUpdate(TKey key, Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<TKey,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>> targetDictionary, Steamworks.SteamNetConnectionStatusChangedCallback_t& connectionStateUpdate)

		if (SteamNetConnections != 0)

		    System.Boolean boolean = local3.TryDequeue()
		else
		    ulong local6 = 0
		endif
        
		return local6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections
	static System.Boolean TryGetCurrentConnectionState(Steamworks.HSteamNetConnection connectionId, Steamworks.SteamNetConnectionStatusChangedCallback_t& connectionState)
		System.UInt32 local2 = connectionId.m_HSteamNetConnection
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Steamworks.SteamNetConnectionStatusChangedCallback_t> _MostRecentUpdates = Stunlock.Network.Steam.Wrapper.SteamNetConnections._MostRecentUpdates

		System.Boolean boolean = _MostRecentUpdates.TryGetValue()
		return boolean
		System.Int32 120 = 120
		ulong local6 = 0
		return local6
		throw new System.NullReferenceException()


