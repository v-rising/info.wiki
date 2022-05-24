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
            goto INSN_182C16E60
        endif
		return stressTestClient
		throw new System.NullReferenceException()

		INSN_182C16E60:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClientManager
	System.Void Destroy()

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		System.Threading.Monitor.Enter(this, local2) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients
		System.Int32 _size = _StressTestClients._size

		if (_size == 0)
            goto INSN_182C170DB
        endif
		System.Int32 local6 = _size - 1
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		this.Destroy(local2) //(StressTestClient stressTestClient)

		INSN_182C170DB:

		if ( == 0)
            goto INSN_182C170F8
        endif

		System.Threading.Monitor.Exit()

		INSN_182C170F8:

		if (constant10 != 0)
            goto INSN_182C17117
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C17117:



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
            goto INSN_182C16F72
        endif
		throw new System.MissingMethodException()

		INSN_182C16F72:

		System.Boolean isCreated2 = .IsCreated

		if (isCreated2 == False)
            goto INSN_182C16F96
        endif
		throw new System.MissingMethodException()

		INSN_182C16F96:

		System.Boolean isCreated3 = .IsCreated

		if (isCreated3 == False)
            goto INSN_182C16FBA
        endif

		.Dispose()

		INSN_182C16FBA:

		System.Boolean isCreated4 = .IsCreated

		if (isCreated4 == False)
            goto INSN_182C16FDE
        endif
		throw new System.MissingMethodException()

		INSN_182C16FDE:
		System.Collections.Generic.List`1<ProjectM.StressTestClient> _StressTestClients = this._StressTestClients

		System.Boolean boolean = _StressTestClients.Remove(stressTestClient) //(T item)

		if ( == 0)
            goto INSN_182C17014
        endif

		System.Threading.Monitor.Exit()

		INSN_182C17014:

		if (constant41 != 0)
            goto INSN_182C17033
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C17033:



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
                goto INSN_182C17775
            endif

		    if (local2 == 0)
                goto INSN_182C1774E
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182C1774E:

		    System.Threading.Thread.Sleep(-1) //(Int32 millisecondsTimeout)
		endwhile
        
		return

		INSN_182C17775:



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
            
		    goto INSN_182C172FC
            

		    if ( == 0)
                goto INSN_182C1734A
            endif

		    System.Threading.Monitor.Exit(this) //(Object obj)

		    INSN_182C1734A:

		    if (local7 != 0)
                goto INSN_182C1735D
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_182C1735D:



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
            goto INSN_182C17454
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_182C17454:

		if (local12 != 0)
            goto INSN_182C1747E
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C1747E:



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
            goto INSN_182C16B66
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_182C16B66:

		if (local10 != 0)
            goto INSN_182C16B8A
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C16B8A:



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
            goto INSN_182C17212
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_182C17212:

		if (local13 != 0)
            goto INSN_182C17242
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C17242:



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
            goto INSN_182C16C9A
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_182C16C9A:

		if (local12 != 0)
            goto INSN_182C16CCB
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C16CCB:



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
            goto INSN_182C175DA
        endif

		System.Threading.Monitor.Exit(this) //(Object obj)

		INSN_182C175DA:

		if (local11 != 0)
            goto INSN_182C17604
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182C17604:


