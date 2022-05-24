Type: ProjectM.ClientBootstrapSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ClientBootstrapSystem/ConnectionData
		ProjectM.ClientBootstrapSystem/<>c__DisplayClass57_0
		ProjectM.ClientBootstrapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: TIME_TO_WAIT_FOR_LOCAL_SERVER_STARTUP
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: MAX_CONNECT_RETRIES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: RETRY_DELAY
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: _StatusChangedEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ReceivePacketQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _HailMessageAccessor
		Type: SingletonAccessor`1<ProjectM.Network.HailMessage>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ClientNetworkStateAccessor
		Type: SingletonAccessor`1<ProjectM.Network.ClientNetworkState>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _IsGameDataInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _GameDataManager
		Type: ProjectM.GameDataManager
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _SceneSystem
		Type: Unity.Scenes.SceneSystem
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _NetClient
		Type: Stunlock.Network.IClientNetworkLayer
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ActiveConnectionData
		Type: ProjectM.ClientBootstrapSystem/ConnectionData
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ConnectionString
		Type: System.String
		Offset in Defining Type: 0x98
		Has Default: False

	Field: SessionGuid
		Type: System.Guid
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _DefaultNetworkData
		Type: Stunlock.Network.Lidgren.ClientNetworkData
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _PacketPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _ClientCreateData
		Type: ProjectM.ClientCreateData
		Offset in Defining Type: 0x138
		Has Default: False

	Field: <VFXReplacementSettings>k__BackingField
		Type: VFXReplacementSettings
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _QueuedConnectRequest
		Type: System.Nullable`1<Stunlock.Network.ClientConnectData>
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _LastConnectData
		Type: Stunlock.Network.ClientConnectData
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: _SetupWorldState
		Type: ProjectM.SetupWorldState
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: _HasBeenConnected
		Type: System.Boolean
		Offset in Defining Type: 0x1F4
		Has Default: False

	Field: _RequestedDisconnect
		Type: System.Boolean
		Offset in Defining Type: 0x1F5
		Has Default: False

	Field: _SetClientStateToRunning
		Type: System.Boolean
		Offset in Defining Type: 0x1F6
		Has Default: False

	Field: _NextConnectionAttempt
		Type: System.Double
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: RetryAttempts
		Type: System.Int32
		Offset in Defining Type: 0x200
		Has Default: False

	Field: ClientLoadProgress
		Type: System.Int32
		Offset in Defining Type: 0x204
		Has Default: False

	Field: ClientLoadProgressMax
		Type: System.Int32
		Offset in Defining Type: 0x208
		Has Default: False

	Field: GameBootstrap
		Type: ProjectM.GameBootstrap
		Offset in Defining Type: 0x210
		Has Default: False

	Field: ClientState
		Type: ProjectM.ClientState
		Offset in Defining Type: 0x218
		Has Default: False

	Field: DisconnectChangeReason
		Type: Stunlock.Network.ConnectionStatusChangeReason
		Offset in Defining Type: 0x21C
		Has Default: False

	Field: DisconnectReasonExtraData
		Type: System.String
		Offset in Defining Type: 0x220
		Has Default: False

	Field: ServerLoadProgress
		Type: ProjectM.Network.ServerLoadProgress
		Offset in Defining Type: 0x228
		Has Default: False

	Field: VersionMismatchError
		Type: ProjectM.Network.VersionMismatchError
		Offset in Defining Type: 0x230
		Has Default: False

	Field: HailMessageStruct
		Type: ProjectM.HailMessageStruct_Server
		Offset in Defining Type: 0x238
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xAA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xAB8
		Has Default: False

	Method: get_VFXReplacementSettings:
		Accessibility: Public
		Return Type: VFXReplacementSettings
		File Offset 0x023EE800
		Ram Offset 0x1823efa00
		Virtual Method Slot: 65535

	Method: set_VFXReplacementSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023EE8D0
		Ram Offset 0x1823efad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VFXReplacementSettings
			Default Value: 
	Method: get_ConnectRequestIsEnqueued:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023EE4B0
		Ram Offset 0x1823ef6b0
		Virtual Method Slot: 65535

	Method: get_HasBeenConnected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023EE560
		Ram Offset 0x1823ef760
		Virtual Method Slot: 65535

	Method: get_LastConnectionData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectData
		File Offset 0x023EE570
		Ram Offset 0x1823ef770
		Virtual Method Slot: 65535

	Method: get_ConnectionStatus:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectState
		File Offset 0x023EE4F0
		Ram Offset 0x1823ef6f0
		Virtual Method Slot: 65535

	Method: get_Latency:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x023EE690
		Ram Offset 0x1823ef890
		Virtual Method Slot: 65535

	Method: get_SkipClickToFade:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023EE7E0
		Ram Offset 0x1823ef9e0
		Virtual Method Slot: 65535

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x023EE6F0
		Ram Offset 0x1823ef8f0
		Virtual Method Slot: 65535

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EE810
		Ram Offset 0x1823efa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: GetNetworkStats:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportStats
		File Offset 0x023EC1B0
		Ram Offset 0x1823ed3b0
		Virtual Method Slot: 65535

	Method: GetLoadToTargetWorldConfig:
		Accessibility: Private
		Return Type: ProjectM.LoadToTargetWorld
		File Offset 0x023EC190
		Ram Offset 0x1823ed390
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023ED160
		Ram Offset 0x1823ee360
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023EDA00
		Ram Offset 0x1823eec00
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x023ED530
		Ram Offset 0x1823ee730
		Virtual Method Slot: 9

	Method: BeginSetupClient:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EAF80
		Ram Offset 0x1823ec180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameBootstrap
			Type: ProjectM.GameBootstrap
			Default Value: 
	Method: BeginSetupClientWorld:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023EA880
		Ram Offset 0x1823eba80
		Virtual Method Slot: 65535

	Method: FinalizeSetupClient:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EBB70
		Ram Offset 0x1823ecd70
		Virtual Method Slot: 65535

	Method: HasLoadedAllChunks:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x023EC210
		Ram Offset 0x1823ed410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EB180
		Ram Offset 0x1823ec380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectAddress
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
		Parameter 1:
			Name: platformId
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: sessionTicket
			Type: System.Byte[]
			Default Value: 
		Parameter 3:
			Name: password
			Type: System.String
			Default Value: 
	Method: CreateNetClient:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023EB550
		Ram Offset 0x1823ec750
		Virtual Method Slot: 65535

	Method: OnLoadingDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023ED640
		Ram Offset 0x1823ee840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadingData
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: UpdateConnectRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023EE000
		Ram Offset 0x1823ef200
		Virtual Method Slot: 65535

	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EBAB0
		Ram Offset 0x1823eccb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graceful
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 3
	Method: SendPacketToServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023EDD20
		Ram Offset 0x1823eef20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: lengthBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: OnClientConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023EC6B0
		Ram Offset 0x1823ed8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hailData
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: OnClientDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023EC970
		Ram Offset 0x1823edb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionStatusChangeReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 1:
			Name: extraData
			Type: System.String
			Default Value: 
	Method: OnDataReceivedClient:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023ED3E0
		Ram Offset 0x1823ee5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: OnStateSyncReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023ED820
		Ram Offset 0x1823eea20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: CreateReceivedPacketEntity:
		Accessibility: Private
		Return Type: Unity.Entities.DynamicBuffer`1<System.Byte>
		File Offset 0x023EB970
		Ram Offset 0x1823ecb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lengthBits
			Type: System.Int32
			Default Value: 
	Method: OnReliableEventsReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023ED660
		Ram Offset 0x1823ee860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x023ECFC0
		Ram Offset 0x1823ee1c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x023EDEA0
		Ram Offset 0x1823ef0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 