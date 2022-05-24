Type: StressTestClientManager


	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Int32 get_ClientCount()
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		System.Int32 _size = _StressTestClients._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void .ctor(System.Boolean useThreading)
		this._ThreadSleepDurationMs = 16.666666

		base..ctor()
		System.Collections.Generic.List`1<ProjectM.StressTestClient> list = new System.Collections.Generic.List`1<ProjectM.StressTestClient>()

		list..ctor()
		this._StressTestClients = list
		this._UseThreading = useThreading

		if (useThreading != False)
		    System.Threading.ParameterizedThreadStart parameterizedThreadStart = new System.Threading.ParameterizedThreadStart()

		    parameterizedThreadStart..ctor(this, {'ThreadUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Threading.Thread thread = new System.Threading.Thread()

		    thread..ctor(parameterizedThreadStart) //(ParameterizedThreadStart start)
		    this._Thread = thread
		    System.Threading.Thread _Thread = this._Thread

		    _Thread.IsBackground = True
		    System.Threading.Thread _Thread2 = this._Thread

		    _Thread2.Name = "StressTestClientManagerUpdateThread"
		    System.Threading.Thread _Thread3 = this._Thread

		    _Thread3.Start()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	ProjectM.StressTestClient Create(System.UInt32 index, Stunlock.Network.ClientConnectData clientConnectData, System.String characterName, System.Boolean move, System.Boolean attack, System.Boolean respawn, System.Boolean createThreaded)
		. = 18446744073709551614
		ulong local8 = 0

		System.Threading.Monitor.Enter(this, local8) //(Object obj, Boolean& lockTaken)
		ProjectM.StressTestClient stressTestClient = new ProjectM.StressTestClient()
		  = clientConnectData.
		  = clientConnectData.
		System.UInt64 platformId = clientConnectData.PlatformId
		System.String password = clientConnectData.Password

		stressTestClient..ctor()
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients

		_StressTestClients.Add(stressTestClient) //(T item)

		if ( != 0)

		    System.Threading.Monitor.Exit()
		endif
        

		if (constant16 != 0)
            goto INSN_184BA9800
        endif
		return stressTestClient
		throw new System.NullReferenceException()

		INSN_184BA9800:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void Destroy()
		ulong local2 = 0

		System.Threading.Monitor.Enter(this, local2) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		System.Int32 _size = _StressTestClients._size

		if (_size != 0)
		    System.Int32 local6 = _size - 1
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    this.Destroy(local2) //(StressTestClient stressTestClient)
		else
		endif
        

		if ( == 0)
            goto INSN_184BA9A98
        endif

		System.Threading.Monitor.Exit()

		INSN_184BA9A98:

		if (constant10 != 0)
            goto INSN_184BA9AB7
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BA9AB7:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void Destroy(ProjectM.StressTestClient stressTestClient)
		ulong local3 = 0

		System.Threading.Monitor.Enter(this, local3) //(Object obj, Boolean& lockTaken)
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer = stressTestClient._ClientNetworkLayer

		if (_ClientNetworkLayer != 0)
		endif
        

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
            goto INSN_184BA9912
        endif
		throw new System.MissingMethodException()

		INSN_184BA9912:

		System.Boolean isCreated2 = .IsCreated

		if (isCreated2 == False)
            goto INSN_184BA9936
        endif
		throw new System.MissingMethodException()

		INSN_184BA9936:

		System.Boolean isCreated3 = .IsCreated

		if (isCreated3 == False)
            goto INSN_184BA995A
        endif

		.Dispose()

		INSN_184BA995A:

		System.Boolean isCreated4 = .IsCreated

		if (isCreated4 == False)
            goto INSN_184BA997E
        endif
		throw new System.MissingMethodException()

		INSN_184BA997E:
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients

		System.Boolean boolean = _StressTestClients.Remove(stressTestClient) //(T item)

		if ( == 0)
            goto INSN_184BA99B4
        endif

		System.Threading.Monitor.Exit()

		INSN_184BA99B4:

		if (constant41 != 0)
            goto INSN_184BA99D3
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BA99D3:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void Update(System.Single timeNow)

		if (this._UseThreading == False)

		    this.UpdateInternal(timeNow) //(Single timeNow)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void UpdateInternal(System.Single timeNow)

		if (this._IsPaused == False)
		    System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		    ulong local3 = 0
		    System.Int32 32 = 32

		    while (local3 < )
		        ulong local4 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _StressTestClients._items
		         local6 = _items[]
		        ulong local7 = 0

		        local6.Update(local7) //(Double timeNow)
		        System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients2 = this._StressTestClients
		        local3 += 1
		         += 8
		    endwhile
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void ThreadUpdate(System.Object obj)
		. = 18446744073709551614
		ulong local2 = 0
		System.Diagnostics.Stopwatch stopwatch = new System.Diagnostics.Stopwatch()

		stopwatch..ctor()

		stopwatch.Start()

		while (this._Stop == False)

		    System.TimeSpan elapsed = stopwatch.Elapsed

		    System.Double totalSeconds = .TotalSeconds
		    ulong local10 = 0

		    System.Threading.Monitor.Enter()

		    this.UpdateInternal(local10) //(Single timeNow)
		    local2 += 1

		    if ( != 0)

		        System.Threading.Monitor.Exit()
		    endif
            

		    if (constant11 != 0)
                goto INSN_184BAA115
            endif

		    if (local2 == 0)
                goto INSN_184BAA0EE
            endif
		    System.Int32 -1 = 4294967295

		    INSN_184BAA0EE:

		    System.Threading.Thread.Sleep(-1) //(Int32 millisecondsTimeout)
		endwhile
        
		return

		INSN_184BAA115:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void Shutdown()
		ulong local2 = 0

		UnityEngine.Debug.Log("StressTestClientManager.Shutdown") //(Object message)
		this._Stop = True

		System.Threading.Monitor.Enter(this, local2) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients

		if ( > 0)
		    local2 += 1

		    if (local2 < 0x2710)

		        this.Destroy()
		    endwhile
            
		    goto INSN_184BA9C9C
            

		    if ( == 0)
                goto INSN_184BA9CEA
            endif

		    System.Threading.Monitor.Exit(this) //(Object obj)

		    INSN_184BA9CEA:

		    if (local7 != 0)
                goto INSN_184BA9CFD
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_184BA9CFD:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void SpreadInWorld(Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk> terrainChunks)
		ulong local3 = 0

		System.Threading.Monitor.Enter(this, local3) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		System.Int32 _size = _StressTestClients._size

		if (local3 < _size)
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _StressTestClients._items
		    T t = _items[local3]

		    t.SendTeleportDebugEvent()
		    local3 += 1
		endif
        

		if ( == 0)
            goto INSN_184BA9DF4
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_184BA9DF4:

		if (local12 != 0)
            goto INSN_184BA9E1E
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BA9E1E:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void AdminAuth()
		ulong local2 = 0

		System.Threading.Monitor.Enter(this, local2) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		System.Int32 _size = _StressTestClients._size

		if (local2 < _size)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _StressTestClients._items
		    T t = _items[local2]

		    t.SendAdminAuth()
		    local2 += 1
		endif
        

		if ( == 0)
            goto INSN_184BA9506
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_184BA9506:

		if (local10 != 0)
            goto INSN_184BA952A
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BA952A:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void SendChatEvent(System.String msg, ProjectM.Network.ChatMessageType msgType)
		System.Int32 local4 = msgType.value__
		ulong local5 = 0

		System.Threading.Monitor.Enter(this, local5) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		System.Int32 _size = _StressTestClients._size

		if (local5 < _size)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _StressTestClients._items
		    T t = _items[local5]

		    t.SendChatEvent()
		    local5 += 1
		endif
        

		if ( == 0)
            goto INSN_184BA9BB2
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_184BA9BB2:

		if (local13 != 0)
            goto INSN_184BA9BE2
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BA9BE2:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void ConfigSettings(System.Boolean move, System.Boolean attack, System.Boolean respawn)
		ulong local5 = 0

		System.Threading.Monitor.Enter(this, local5) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		System.Int32 _size = _StressTestClients._size

		if (local5 < _size)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _StressTestClients._items
		    T t = _items[local5]
		    t. = attack
		    t. = move
		    t. = respawn
		    local5 += 1
		endif
        

		if ( == 0)
            goto INSN_184BA963A
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_184BA963A:

		if (local12 != 0)
            goto INSN_184BA966B
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BA966B:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void TestIncorrectReconnect()
		ulong local2 = 0

		System.Threading.Monitor.Enter(this, local2) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		System.Int32 _size = _StressTestClients._size

		if (local2 < _size)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _StressTestClients._items
		    T t = _items[local2]

		    t.CreateNetwork()
		      = .
		      = .
		      = .
		      = .
		      = .

		    t.Connect()
		    local2 += 1
		endif
        

		if ( == 0)
            goto INSN_184BA9F7A
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_184BA9F7A:

		if (local11 != 0)
            goto INSN_184BA9FA4
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BA9FA4:


