Type: ProjectM.StressTestClient:
	Base Class: 
		System.Object

	Interfaces:

	Field: _CurrentFrame
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _LastServerFrameReceived
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: _ClientNetworkLayer
		Type: Stunlock.Network.IClientNetworkLayer
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ByteBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _HailDataBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ReceivedServerFrames
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.ReceivedServerFrame>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _InputCommands
		Type: Unity.Collections.NativeList`1<ProjectM.Network.InputCommandBufferElement>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _MoveDirection
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _InputsDown
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _LastMovementInputTime
		Type: System.Double
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _LastAbilityInputTime
		Type: System.Double
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _LastRespawnTime
		Type: System.Double
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _CharacterName
		Type: System.String
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _LastTime
		Type: System.Double
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Move
		Type: System.Boolean
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _Attack
		Type: System.Boolean
		Offset in Defining Type: 0xA1
		Has Default: False

	Field: _Respawn
		Type: System.Boolean
		Offset in Defining Type: 0xA2
		Has Default: False

	Field: _CreateThreaded
		Type: System.Boolean
		Offset in Defining Type: 0xA3
		Has Default: False

	Field: _Index
		Type: System.UInt32
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: _HailMessageStruct
		Type: ProjectM.HailMessageStruct_Server
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _ConnectData
		Type: Stunlock.Network.ClientConnectData
		Offset in Defining Type: 0x918
		Has Default: False

	Field: _HailData
		Type: Stunlock.Network.NetBufferOut
		Offset in Defining Type: 0x968
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C19260
		Ram Offset 0x182c1a460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: connectData
			Type: Stunlock.Network.ClientConnectData
			Default Value: 
		Parameter 2:
			Name: characterName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: move
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: attack
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: respawn
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: createThreadedThreaded
			Type: System.Boolean
			Default Value: False
	Method: CreateNetwork:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C16F30
		Ram Offset 0x182c18130
		Virtual Method Slot: 65535

	Method: OnClientDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: changereason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 1:
			Name: extradata
			Type: System.String
			Default Value: 
	Method: OnDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C17510
		Ram Offset 0x182c18710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: OnClientConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C173F0
		Ram Offset 0x182c185f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hailData
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: get_ConnectionData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectData
		File Offset 0x02C19550
		Ram Offset 0x182c1a750
		Virtual Method Slot: 65535

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x02C19640
		Ram Offset 0x182c1a840
		Virtual Method Slot: 65535

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C19710
		Ram Offset 0x182c1a910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C16830
		Ram Offset 0x182c17a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectData
			Type: Stunlock.Network.ClientConnectData
			Default Value: 
		Parameter 1:
			Name: hailData
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C172D0
		Ram Offset 0x182c184d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportStats
		File Offset 0x02C17330
		Ram Offset 0x182c18530
		Virtual Method Slot: 65535

	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x02C18100
		Ram Offset 0x182c19300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferOut
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C18D70
		Ram Offset 0x182c19f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C18F10
		Ram Offset 0x182c1a110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: SendRespawnEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C18580
		Ram Offset 0x182c19780
		Virtual Method Slot: 65535

	Method: CreateInputCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C169A0
		Ram Offset 0x182c17ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: delta
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: ConfigSettings:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C16810
		Ram Offset 0x182c17a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: move
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: attack
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: respawn
			Type: System.Boolean
			Default Value: 
	Method: SendTeleportDebugEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C18870
		Ram Offset 0x182c19a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunks
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk>
			Default Value: 
		Parameter 1:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
	Method: SendChatEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C178D0
		Ram Offset 0x182c18ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: msgType
			Type: ProjectM.Network.ChatMessageType
			Default Value: 
	Method: SendRegisterName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C18210
		Ram Offset 0x182c19410
		Virtual Method Slot: 65535

	Method: SendCreateCharacter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C17C70
		Ram Offset 0x182c18e70
		Virtual Method Slot: 65535

	Method: SendAdminAuth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C175F0
		Ram Offset 0x182c187f0
		Virtual Method Slot: 65535

	Method: TestIncorrectReconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C18EA0
		Ram Offset 0x182c1a0a0
		Virtual Method Slot: 65535
