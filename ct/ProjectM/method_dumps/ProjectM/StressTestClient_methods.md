Type: StressTestClient


	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void .ctor(System.UInt32 index, Stunlock.Network.ClientConnectData connectData, System.String characterName, System.Boolean move, System.Boolean attack, System.Boolean respawn, System.Boolean createThreadedThreaded)
		ulong local8 = 0
		this._LastServerFrameReceived = 4294967295

		this.OnClientDisconnected()
		this._Move = local8
		this._Attack = local8
		this._Respawn = local8
		this._Index = index
		System.Int32 0 = 0
		System.Int64 local10 = 0 * 0x27D4EB2D
		this._Random = local10
		this._CharacterName = characterName
		  = connectData.
		this._ConnectData = constant10
		  = connectData.
		this. = 
		System.UInt64 platformId = connectData.PlatformId
		this. = constant10
		System.String password = connectData.Password
		this._ConnectData.PlatformId = platformId
		this._ConnectData.Password = password
		ulong local14 = 0

		..ctor()
		ulong local16 = 0
		this._ByteBuffer = local14

		..ctor()
		ulong local18 = 0
		this._ReceivedServerFrames = local16
		System.Int32 4 = 4

		..ctor(128, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local19 = 0
		this._InputCommands = local18

		..ctor(0x800, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._HailDataBuffer = local19

		..ctor()

		.Write({'30' (constant value of type System.Byte)}) //(Byte source)

		ProjectM.HailMessageStruct_Client.FromConnectData()

		ProjectM.HailMessageStruct_Client.Serialize()
		this._CreateThreaded = .ctor

		if (.ctor == 0)
		    ulong local26 = 0

		    this.CreateNetwork()
		      = connectData.
		      = connectData.

		    this.Connect(local26, local8) //(ClientConnectData connectData, NetBufferOut& hailData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void CreateNetwork()
		Stunlock.Network.ClientDataReceivedDelegate clientDataReceivedDelegate = new Stunlock.Network.ClientDataReceivedDelegate()

		clientDataReceivedDelegate..ctor(this, {'OnDataReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Stunlock.Network.ClientConnectedDelegate clientConnectedDelegate = new Stunlock.Network.ClientConnectedDelegate()

		clientConnectedDelegate..ctor(this, {'OnClientConnected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Stunlock.Network.ClientDisconnectedDelegate clientDisconnectedDelegate = new Stunlock.Network.ClientDisconnectedDelegate()

		clientDisconnectedDelegate..ctor(this, {'OnClientDisconnected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local8 = 0

		ProjectM.EditorSettings editorSettings = ProjectM.SettingsManager.EditorSettings
		ulong local10 = 0

		ProjectM.EditorSettings editorSettings2 = ProjectM.SettingsManager.EditorSettings
		ulong local12 = 0

		ProjectM.EditorSettings editorSettings3 = ProjectM.SettingsManager.EditorSettings
		ulong local14 = 0

		ProjectM.EditorSettings editorSettings4 = ProjectM.SettingsManager.EditorSettings
		ulong local16 = 0

		ProjectM.EditorSettings editorSettings5 = ProjectM.SettingsManager.EditorSettings

		if (editorSettings5.UseLidgrenNetwork == False)
		    Stunlock.Network.Steam.ClientSteamTransportLayer clientSteamTransportLayer = new Stunlock.Network.Steam.ClientSteamTransportLayer()

		    clientSteamTransportLayer..ctor()
		else
		    ulong local20 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		    ulong local24 = 0

		    ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient2 = clientSettings2.GameClient
		    Stunlock.Network.Lidgren.LidgrenClient lidgrenClient = new Stunlock.Network.Lidgren.LidgrenClient()

		    lidgrenClient..ctor()
		endif
        
		Stunlock.Network.ClientNetworkLayer clientNetworkLayer = new Stunlock.Network.ClientNetworkLayer()

		clientNetworkLayer..ctor()
		this._ClientNetworkLayer = clientNetworkLayer
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void OnClientDisconnected(Stunlock.Network.ConnectionStatusChangeReason changereason, System.String extradata)



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void OnDataReceived(Stunlock.Network.NetBufferIn& netBufferIn)

		System.Byte byte = netBufferIn.ReadByte()

		if (byte == constant6)

		    System.Int32 int32 = netBufferIn.ReadInt32()
		    this._LastServerFrameReceived = int32
		    Unity.Collections.NativeArray`1<ProjectM.Network.ReceivedServerFrame> _ReceivedServerFrames = this._ReceivedServerFrames
		    _ReceivedServerFrames.m_Buffer = int32
		    return
		endif
        

		if (byte == constant8)
            goto INSN_182C187D6
        endif

		System.String string = System.String.Format("OnDataReceivedClient - Incorrect packetType: {0} received.", byte) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_182C187D6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void OnClientConnected(Stunlock.Network.NetBufferIn& hailData)
		ulong local2 = 0

		UnityEngine.Debug.Log("StressTestClient: Connected") //(Object message)

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)

		    if (hailData.m_bitLength != 0)

		        System.Boolean boolean = ProjectM.HailMessageStruct_Server.Deserialize()

		        if (boolean == False)

		            UnityEngine.Debug.LogError("StressTestClient: Failed to deserialize HailMessage") //(Object message)
		        endif
                

		        this.SendRegisterName()

		        if ( == 0)
                    goto INSN_182C186F9
                endif

		        this.SendCreateCharacter()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	Stunlock.Network.ClientConnectData get_ConnectionData()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local1 = 0

		if (local1 < )
		    local1 += local1

		    if ( == IClientNetworkLayer)
                goto INSN_182C1A81D
            endif
		    local1 += 1
		endif
        
		System.Int64 local2 = 1
		  = local1.
		  = local1.
		this. = constant9
		  = local1.
		this._CurrentFrame = 
		  = local1.
		this._ByteBuffer = constant9
		  = local1.
		this._HailDataBuffer = 
		this._ReceivedServerFrames = constant9
		return this

		INSN_182C1A81D:
		 += constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	Stunlock.Network.SimulationData get_SimulatedLatency()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local1 = 0

		if (local1 < )
		    local1 += local1

		    if ( == IClientNetworkLayer)
                goto INSN_182C1A8EA
            endif
		    local1 += 1
		endif
        
		System.Int64 local2 = 2
		this. = 
		return this

		INSN_182C1A8EA:
		 += constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer = this._ClientNetworkLayer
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

	Declaring Type: ProjectM.StressTestClient
	System.Void Connect(Stunlock.Network.ClientConnectData connectData, Stunlock.Network.NetBufferOut& hailData)
		  = connectData.
		this._ConnectData = constant4
		  = connectData.
		this. = 
		System.UInt64 platformId = connectData.PlatformId
		this. = constant4
		System.String password = connectData.Password
		this._ConnectData.PlatformId = platformId
		this._ConnectData.Password = password
		this._HailData = constant6
		Unity.Collections.NativeList`1<System.Byte> m_sourceList = hailData.m_sourceList
		this._HailData.m_sourceList = m_sourceList
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer = this._ClientNetworkLayer
		ulong local8 = 0

		if (local8 < local9)
		    local8 += local8
		    local8 += 1
		endif
        
		  = local8.
		  = connectData.
		  = connectData.
		System.UInt64 platformId2 = connectData.PlatformId
		System.String password2 = connectData.Password
		return
		 += constant12
		local8 += 408
		local8 += constant13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void Disconnect(Stunlock.Network.ConnectionStatusChangeReason reason)
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer = this._ClientNetworkLayer

		if (_ClientNetworkLayer != 0)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	Stunlock.Network.ClientTransportStats GetNetworkData()
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer = this._ClientNetworkLayer
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2
		    local2 += 1
		endif
        

		Stunlock.Network.ClientConnectState connectState = _ClientNetworkLayer.ConnectState
		return connectState
		 += IClientNetworkLayer
		connectState += constant5
		  = connectState.

		Stunlock.Network.ClientConnectState connectState2 = _ClientNetworkLayer.ConnectState
		return connectState2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	Stunlock.Network.StunNetSendResult SendMessage(Stunlock.Network.NetBufferOut& netBufferOut, System.Boolean reliable)
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer = this._ClientNetworkLayer

		if (IClientNetworkLayer == 4)
		    Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer2 = this._ClientNetworkLayer
		    ulong local6 = 0

		    if (local6 < local7)
		        local6 += local6
		        local6 += 1
		    endif
            

		    Stunlock.Network.ClientConnectState connectState = _ClientNetworkLayer2.ConnectState
		    return connectState
		    netBufferOut += netBufferOut
		    connectState += constant8
		endif
        
		ulong local10 = 0
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void Shutdown(Stunlock.Network.ConnectionStatusChangeReason reason)
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer = this._ClientNetworkLayer

		if (_ClientNetworkLayer != 0)
		endif
        

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
            goto INSN_182C1A026
        endif
		throw new System.MissingMethodException()

		INSN_182C1A026:

		System.Boolean isCreated2 = .IsCreated

		if (isCreated2 == False)
            goto INSN_182C1A04A
        endif
		throw new System.MissingMethodException()

		INSN_182C1A04A:

		System.Boolean isCreated3 = .IsCreated

		if (isCreated3 == False)
            goto INSN_182C1A06E
        endif

		.Dispose()

		INSN_182C1A06E:

		System.Boolean isCreated4 = .IsCreated

		if (isCreated4 == False)
            goto INSN_182C1A092
        endif
		throw new System.MissingMethodException()

		INSN_182C1A092:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void Update(System.Double timeNow)
		ulong local2 = 0
		ulong local5 = 0

		if (this._CreateThreaded != local5)
		    this._CreateThreaded = local5

		    this.CreateNetwork()
		      = this.
		      = this.

		    this.Connect()
		endif
        
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer = this._ClientNetworkLayer

		if (_ClientNetworkLayer == 0)
            goto INSN_182C1A41C
        endif
		ulong local12 = 0
		ulong local13 = 0

		if (local12 >= local14)
            goto INSN_182C1A27B
        endif
		local12 += local12
		local12 += 1

		INSN_182C1A27B:
		  = local12.
		Stunlock.Network.IClientNetworkLayer _ClientNetworkLayer2 = this._ClientNetworkLayer

		if (local12 != 4)
            goto INSN_182C1A40C
        endif

		if (this._LastServerFrameReceived == -1)
            goto INSN_182C1A40C
        endif
		ulong local18 = 0

		this.CreateInputCommand(local13, timeNow) //(Single delta, Double timeNow)

		if (this._Respawn == local12)
            goto INSN_182C1A308
        endif

		if (this._Respawn <= local12)
            goto INSN_182C1A308
        endif

		this.SendRespawnEvent()

		INSN_182C1A308:
		System.Int32 _LastServerFrameReceived = this._LastServerFrameReceived

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()
		Unity.Collections.NativeArray`1<ProjectM.Network.ReceivedServerFrame> _ReceivedServerFrames = this._ReceivedServerFrames

		.SerializeUserInput(local12, _ReceivedServerFrames, local18) //(ClientNetworkState& networkState, NativeArray`1 receivedServerFrames, NativeArray`1 dstBuffer)
		Unity.Collections.NativeArray`1<System.Byte> _ByteBuffer = this._ByteBuffer

		..ctor(_ByteBuffer, _LastServerFrameReceived) //(NativeArray`1 buffer, Int32 bitsOffset)
		ulong local32 = 0

		Stunlock.Network.StunNetSendResult stunNetSendResult = this.SendMessage(local5, local32) //(NetBufferOut& netBufferOut, Boolean reliable)

		INSN_182C1A40C:

		INSN_182C1A41C:
		return
		 += constant22
		stunNetSendResult += constant25
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void SendRespawnEvent()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.UInt32 _Index = this._Index

		System.String string = System.String.Format("Sending respawn for stress test client {0}", _Index) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		..ctor()
		ulong local10 = 0
		ulong local12 = 0

		..ctor(local1, local12) //(NativeArray`1 buffer, Int32 bitsOffset)
		System.Int64 local14 = 1

		.Write(local14) //(Byte source)

		[instruction error - managed method being called is null]

		System.Int32 lengthBytes = .LengthBytes
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkEventType networkEventType = NetworkEvents.GetNetworkEventType<ProjectM.Network.CharacterRespawnEvent>()
		System.Int32 local22 = networkEventType.EventId

		[instruction error - managed method being called is null]

		.Serialize(local10) //(NetBufferOut& netBuffer)

		System.Int32 lengthBytes2 = .LengthBytes
		lengthBytes2 -= lengthBytes
		ulong local26 = 0

		System.UInt32 uInt32 = .HashData(lengthBytes, lengthBytes2, local26) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		[instruction error - managed method being called is null]
		System.Int64 local30 = 1

		Stunlock.Network.StunNetSendResult stunNetSendResult = this.SendMessage(local10, local30) //(NetBufferOut& netBufferOut, Boolean reliable)
		throw new System.MissingMethodException()

		if (_Index == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void CreateInputCommand(System.Single delta, System.Double timeNow)
		ulong local5 = 0

		System.Int32 length = .Length
		System.Int32 2 = 2

		if (length > 0)

		    T item = .Item
		      = .
		    this._InputCommands = constant15
		      = .
		    this._InputCommands = delta
		      = .
		    this._InputCommands = constant15
		      = .
		    this._InputCommands = delta
		      = .
		    this._InputCommands = constant15
		      = .
		    this._InputCommands = delta
		      = .
		    this._InputCommands = constant15
		    this._InputCommands = delta

		    if (length == 0)
		          = .
		        this._InputCommands = constant16
		          = .
		        System.Int32 _LastServerFrameReceived = this._LastServerFrameReceived
		        this._InputCommands = delta
		        this._InputCommands = constant16

		        .RemoveAt(local5) //(Int32 index)
		        local5 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    if (this._Move != False)
                goto INSN_182C17D75
            endif
		    Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero
		      = .

		    INSN_182C17D75:

		    if (this._Move <= False)
                goto INSN_182C17FA2
            endif
		    Unity.Mathematics.Random _Random = this._Random
		    System.UInt32 local15 = _Random.state
		    this._Random = local15

		    if (_Random == 1)
                goto INSN_182C17D59
            endif
		    this._Random = local15
		    System.Single local16 = delta * 3.1415927
		    ulong local17 = 0
		    ulong local18 = 0
		    this._MoveDirection = local17
		    this._MoveDirection.y = local18
		    ulong local19 = 0
		    this._MoveDirection = constant22
		    this._MoveDirection.y = local19

		    INSN_182C17FA2:

		    if (this._Attack != False)
                goto INSN_182C17FCD
            endif
		    this._InputsDown = 0

		    INSN_182C17FCD:

		    if (this._Attack <= False)
                goto INSN_182C18040
            endif
		    Unity.Mathematics.Random _Random2 = this._Random
		    System.UInt32 local21 = _Random2.state
		    local15 = local21
		    this._Random = local15

		    if (_Random2 == 1)
                goto INSN_182C17FC3
            endif
		    local21 = local15
		    local21 = local15
		    this._Random = local21
		    this._InputsDown = 2

		    INSN_182C18040:
		    Unity.Mathematics.float2 _MoveDirection = this._MoveDirection
		    System.Single single = this._MoveDirection.y
		    ulong local29 = 0
		    ulong local30 = 0

		    .Add()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void ConfigSettings(System.Boolean move, System.Boolean attack, System.Boolean respawn)
		this._Attack = attack
		this._Move = move
		this._Respawn = respawn
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void SendTeleportDebugEvent(Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk>& terrainChunks, Unity.Mathematics.Random& random)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local6 = 1024
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(local6, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local7 = 0
		ulong local9 = 0

		..ctor(local3, local9) //(NativeArray`1 buffer, Int32 bitsOffset)
		System.Int64 local11 = 1

		.Write(local11) //(Byte source)

		[instruction error - managed method being called is null]

		System.Int32 lengthBytes = .LengthBytes
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		System.Boolean isCreated = terrainChunks.IsCreated

		if (isCreated == False)
		    random.state = constant24
		    System.Single local23 = local22 * 4000
		    System.Single local24 = local21 * 4000

		    Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()
		else
		      = terrainChunks.
		    random.state = constant25
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Mathematics.float2 worldCenter = .GetWorldCenter()
		endif
        
		System.UInt32 _Index = this._Index

		System.String string = System.String.Format("Requesting teleport of stress test client {0} to position: {1}", _Index, _Index) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)

		ProjectM.Network.NetworkEventType networkEventType = NetworkEvents.GetNetworkEventType<ProjectM.Network.TeleportDebugEvent>()
		System.Int32 local39 = networkEventType.EventId

		[instruction error - managed method being called is null]

		.Serialize(local7) //(NetBufferOut& netBuffer)

		System.Int32 lengthBytes2 = .LengthBytes
		lengthBytes2 -= lengthBytes
		ulong local43 = 0

		System.UInt32 uInt32 = .HashData(lengthBytes, lengthBytes2, local43) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		[instruction error - managed method being called is null]
		System.Int64 local47 = 1

		Stunlock.Network.StunNetSendResult stunNetSendResult = this.SendMessage(local7, local47) //(NetBufferOut& netBufferOut, Boolean reliable)
		throw new System.MissingMethodException()

		if (_Index != 0)
            goto INSN_182C19F64
        endif
		return

		INSN_182C19F64:



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void SendChatEvent(System.String msg, ProjectM.Network.ChatMessageType msgType)
		. = 18446744073709551614
		System.Int32 local3 = msgType.value__
		ulong local4 = 0
		ulong local7 = 0
		System.Int64 local9 = 1024
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(local9, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local10 = 0
		ulong local12 = 0

		..ctor(local4, local12) //(NativeArray`1 buffer, Int32 bitsOffset)
		System.Int64 local14 = 1

		.Write(local14) //(Byte source)

		[instruction error - managed method being called is null]

		System.Int32 lengthBytes = .LengthBytes
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		System.Int32 4 = 4
		  = fixedString512.
		System.UInt32 _Index = this._Index

		System.String string = System.String.Format("sending chat msg of stress test client {0} : {1}", _Index, msg) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)

		ProjectM.Network.NetworkEventType networkEventType = NetworkEvents.GetNetworkEventType<ProjectM.Network.ChatMessageEvent>()
		System.Int32 local36 = networkEventType.EventId

		[instruction error - managed method being called is null]

		.Serialize(local10) //(NetBufferOut& netBuffer)

		System.Int32 lengthBytes2 = .LengthBytes
		lengthBytes2 -= lengthBytes
		ulong local40 = 0

		System.UInt32 uInt32 = .HashData(lengthBytes, lengthBytes2, local40) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		[instruction error - managed method being called is null]
		System.Int64 local44 = 1

		Stunlock.Network.StunNetSendResult stunNetSendResult = this.SendMessage(local10, local44) //(NetBufferOut& netBufferOut, Boolean reliable)
		throw new System.MissingMethodException()

		if (_Index == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void SendRegisterName()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int64 local4 = 1024
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(local4, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local5 = 0
		ulong local7 = 0

		..ctor(local1, local7) //(NativeArray`1 buffer, Int32 bitsOffset)
		System.Int64 local9 = 1

		.Write(local9) //(Byte source)

		[instruction error - managed method being called is null]

		System.Int32 lengthBytes = .LengthBytes
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		System.UInt32 _Index = this._Index
		System.String _CharacterName = this._CharacterName

		System.String string = System.String.Format("Requesting character name of stress test client {0} with characterName: {1}", _Index, _CharacterName) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)

		ProjectM.Network.NetworkEventType networkEventType = NetworkEvents.GetNetworkEventType<ProjectM.Network.RegisterCharacterNameEvent>()
		System.Int32 local28 = networkEventType.EventId

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Int32 lengthBytes2 = .LengthBytes
		lengthBytes2 -= lengthBytes
		ulong local32 = 0

		System.UInt32 uInt32 = .HashData(lengthBytes, lengthBytes2, local32) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		[instruction error - managed method being called is null]
		System.Int64 local36 = 1

		Stunlock.Network.StunNetSendResult stunNetSendResult = this.SendMessage(local5, local36) //(NetBufferOut& netBufferOut, Boolean reliable)
		throw new System.MissingMethodException()

		if (_Index == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void SendCreateCharacter()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 80 = 80
		ulong local3 = 0
		System.Int64 local5 = 1024
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(local5, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local6 = 0
		ulong local8 = 0

		..ctor(local1, local8) //(NativeArray`1 buffer, Int32 bitsOffset)
		System.Int64 local10 = 1

		.Write(local10) //(Byte source)

		[instruction error - managed method being called is null]

		System.Int32 lengthBytes = .LengthBytes
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		Unity.Mathematics.Random _Random = this._Random
		System.UInt32 local17 = _Random.state
		_Random += _Random
		this._Random = local17

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		ulong local24 = 0
		System.UInt32 _Index = this._Index
		System.String _CharacterName = this._CharacterName

		System.String string = System.String.Format("Requesting character creation of stress test client {0} with characterName: {1}", _Index, _CharacterName) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)

		ProjectM.Network.NetworkEventType networkEventType = NetworkEvents.GetNetworkEventType<ProjectM.Network.CreateCharacterEvent>()
		System.Int32 local32 = networkEventType.EventId

		[instruction error - managed method being called is null]

		.Serialize(local6) //(NetBufferOut& netBuffer)

		System.Int32 lengthBytes2 = .LengthBytes
		lengthBytes2 -= lengthBytes
		ulong local36 = 0

		System.UInt32 uInt32 = .HashData(lengthBytes, lengthBytes2, local36) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		[instruction error - managed method being called is null]
		System.Int64 local40 = 1

		Stunlock.Network.StunNetSendResult stunNetSendResult = this.SendMessage(local6, local40) //(NetBufferOut& netBufferOut, Boolean reliable)
		throw new System.MissingMethodException()

		if (_Index == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void SendAdminAuth()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int64 local4 = 1024
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(local4, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local5 = 0
		ulong local7 = 0

		..ctor(local1, local7) //(NativeArray`1 buffer, Int32 bitsOffset)
		System.Int64 local9 = 1

		.Write(local9) //(Byte source)

		[instruction error - managed method being called is null]

		System.Int32 lengthBytes = .LengthBytes
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.UInt32 _Index = this._Index

		System.String string = System.String.Format("Sending AdminAuthEvent for stress test client {0}", _Index) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		ProjectM.Network.NetworkEventType networkEventType = NetworkEvents.GetNetworkEventType<ProjectM.Network.AdminAuthEvent>()
		System.Int32 local21 = networkEventType.EventId

		[instruction error - managed method being called is null]

		System.DateTimeFormat.InvalidFormatForLocal(local1, local5) //(String format, DateTime dateTime)

		System.Int32 lengthBytes2 = .LengthBytes
		lengthBytes2 -= lengthBytes
		ulong local25 = 0

		System.UInt32 uInt32 = .HashData(lengthBytes, lengthBytes2, local25) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		[instruction error - managed method being called is null]
		System.Int64 local29 = 1

		Stunlock.Network.StunNetSendResult stunNetSendResult = this.SendMessage(local5, local29) //(NetBufferOut& netBufferOut, Boolean reliable)
		throw new System.MissingMethodException()

		if (_Index == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.StressTestClient
	System.Void TestIncorrectReconnect()

		this.CreateNetwork()
		Stunlock.Network.ClientConnectData _ConnectData = this._ConnectData
		  = this.
		  = this.
		System.UInt64 platformId = this._ConnectData.PlatformId
		System.String password = this._ConnectData.Password

		this.Connect()
		return


