Type: ProjectM.ServerBootstrapSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		Stunlock.Network.ISendPacketToClient
		ProjectM.IPersistentSystemSerializer

	Nested Types:
		ProjectM.ServerBootstrapSystem/ServerClient
		ProjectM.ServerBootstrapSystem/ProfilerData
		ProjectM.ServerBootstrapSystem/MatchmakingServerData
		ProjectM.ServerBootstrapSystem/AuthSessionResponse
		ProjectM.ServerBootstrapSystem/SessionId
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass70_0
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass80_0
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass89_0
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass90_0
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass99_0
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass102_0
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass107_0
		ProjectM.ServerBootstrapSystem/<>c__DisplayClass107_1
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindClanMembers
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob1

	Static Field: EXPENSIVE_METRICS_DELAY_SECONDS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 40

	Static Field: MID_ACTIVITY_CONSTANT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: HIGH_ACTIVITY_CONSTANT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 100

	Static Field: PLATFORM_USER_UPDATE_INTERVAL
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: _SetupWorldState
		Type: ProjectM.SetupWorldState
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetServer
		Type: Stunlock.Network.IServerNetworkLayer
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DefaultNetworkData
		Type: Stunlock.Network.Lidgren.ServerNetworkData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _FreeApprovedUserIndexes
		Type: System.Collections.Generic.Stack`1<System.Byte>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _FreeApprovedAdminIndexes
		Type: System.Collections.Generic.Stack`1<System.Byte>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _ApprovedUsersLookup
		Type: ProjectM.ServerBootstrapSystem/ServerClient[]
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _NetEndPointToApprovedUserIndex
		Type: System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,System.Int32>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _PlatformIdToApprovedUserIndex
		Type: System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _UserIndexToApprovedUserIndex
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _HailDataBuffer
		Type: Unity.Collections.NativeList`1<System.Byte>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _ServerHostData
		Type: ProjectM.ServerHostData
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _GameBootstrap
		Type: ProjectM.GameBootstrap
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _GameDataManager
		Type: ProjectM.GameDataManager
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _SceneSystem
		Type: Unity.Scenes.SceneSystem
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _SceneLoadSystem
		Type: ProjectM.SceneLoadSystem
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _SteamPlatformSystem
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _KickBanSystem
		Type: ProjectM.KickBanSystem_Server
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _AdminAuthSystem
		Type: ProjectM.AdminAuthSystem
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _PacketBookkeeperSystem
		Type: ProjectM.Network.PacketBookkeeperSystem
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _ServerDiscoveryData
		Type: ProjectM.Network.ServerDiscoveryData
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _EditorSpawnChunkAccessor
		Type: SingletonAccessor`1<ProjectM.Terrain.EditorSpawnChunk>
		Offset in Defining Type: 0x948
		Has Default: False

	Field: _BalanceSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x958
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x968
		Has Default: False

	Field: _InactiveEntitiesToEnable
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x978
		Has Default: False

	Field: _AllowDebugCommands
		Type: System.Boolean
		Offset in Defining Type: 0x988
		Has Default: False

	Field: _IsGameDataInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x989
		Has Default: False

	Field: _LoadingSuccessful
		Type: System.Boolean
		Offset in Defining Type: 0x98A
		Has Default: False

	Field: _AuthSessionResponses
		Type: ProjectM.StructList`1<ProjectM.ServerBootstrapSystem/AuthSessionResponse>
		Offset in Defining Type: 0x990
		Has Default: False

	Field: _ServerDebugSettings
		Type: ProjectM.ServerDebugSettings
		Offset in Defining Type: 0x998
		Has Default: False

	Field: _LoadingDataBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x9A0
		Has Default: False

	Field: _LoadingData
		Type: Stunlock.Network.NetBufferOut
		Offset in Defining Type: 0x9B0
		Has Default: False

	Field: SessionGuid
		Type: System.Guid
		Offset in Defining Type: 0x9D8
		Has Default: False

	Field: SessionGuidAsString
		Type: System.String
		Offset in Defining Type: 0x9E8
		Has Default: False

	Field: MaxUsers
		Type: System.Int32
		Offset in Defining Type: 0x9F0
		Has Default: False

	Field: MaxAdmins
		Type: System.Int32
		Offset in Defining Type: 0x9F4
		Has Default: False

	Field: MinFreeSlotsNeededForNewUsers
		Type: System.Int32
		Offset in Defining Type: 0x9F8
		Has Default: False

	Field: HailMessage_Server
		Type: ProjectM.HailMessageStruct_Server
		Offset in Defining Type: 0xA00
		Has Default: False

	Field: _NextReloadSettingsCheckTime
		Type: System.Double
		Offset in Defining Type: 0x1270
		Has Default: False

	Field: _LastUpdatedMetricsSecond
		Type: System.Int32
		Offset in Defining Type: 0x1278
		Has Default: False

	Field: _GameTags
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x1280
		Has Default: False

	Field: _CachedGameTags
		Type: System.String
		Offset in Defining Type: 0x1288
		Has Default: False

	Field: _GameTagsModified
		Type: System.Boolean
		Offset in Defining Type: 0x1290
		Has Default: False

	Field: _InitServerData
		Type: System.Boolean
		Offset in Defining Type: 0x1291
		Has Default: False

	Field: _NextPlatformUserUpdate
		Type: System.Double
		Offset in Defining Type: 0x1298
		Has Default: False

	Field: <>UpdatePlatformData_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x12A0
		Has Default: False

	Field: <>UpdatePlatformData_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x12B0
		Has Default: False

	Field: <>UpdateActivityLevel_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x12B8
		Has Default: False

	Field: <>UpdateActivityLevel_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x12C8
		Has Default: False

	Field: <>FindDunleyPolygon_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x12D0
		Has Default: False

	Field: <>FindDunleyPolygon_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x12E0
		Has Default: False

	Field: <>UpdateActivityLevel_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x12E8
		Has Default: False

	Field: <>UpdateActivityLevel_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x12F8
		Has Default: False

	Field: <>NetworkEventLogging_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1300
		Has Default: False

	Field: <>NetworkEventLogging_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1310
		Has Default: False

	Field: <>OnGameDataInitialized_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1318
		Has Default: False

	Field: <>OnGameDataInitialized_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1328
		Has Default: False

	Field: <>UpdateLatency_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1330
		Has Default: False

	Field: <>UpdateLatency_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1340
		Has Default: False

	Field: <>OnUserDisconnected_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1348
		Has Default: False

	Field: <>OnUserDisconnected_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1358
		Has Default: False

	Field: <>FindClanMembers_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1360
		Has Default: False

	Field: <>TryAuthenticate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1368
		Has Default: False

	Field: <>TryAuthenticate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1378
		Has Default: False

	Field: <>TryAuthenticate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1380
		Has Default: False

	Field: <>TryAuthenticate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1390
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_1
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1398
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x13A8
		Has Default: False

	Field: _SingletonEntityQuery_ServerGameBalanceSettings_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x13B8
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_4
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x13C8
		Has Default: False

	Field: _SingletonEntityQuery_RelicDropped_5
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x13D8
		Has Default: False

	Method: get_ServerHostData:
		Accessibility: Public
		Return Type: ProjectM.ServerHostData
		File Offset 0x00F663B0
		Ram Offset 0x180f675b0
		Virtual Method Slot: 65535

	Method: get_PersistentIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01E6B880
		Ram Offset 0x181e6ca80
		Virtual Method Slot: 15

	Method: get_ServerIsInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01E6B8B0
		Ram Offset 0x181e6cab0
		Virtual Method Slot: 65535

	Method: get_GameBootstrap:
		Accessibility: Public
		Return Type: ProjectM.GameBootstrap
		File Offset 0x00C86220
		Ram Offset 0x180c87420
		Virtual Method Slot: 65535

	Method: get_StartingItemSets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.PrefabGUID>
		File Offset 0x01E6BA50
		Ram Offset 0x181e6cc50
		Virtual Method Slot: 65535

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x01E6B970
		Ram Offset 0x181e6cb70
		Virtual Method Slot: 65535

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E6BA80
		Ram Offset 0x181e6cc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: GetNetworkStats:
		Accessibility: Public
		Return Type: Stunlock.Network.ServerTransportStats
		File Offset 0x01E5DBC0
		Ram Offset 0x181e5edc0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E612D0
		Ram Offset 0x181e624d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E61CC0
		Ram Offset 0x181e62ec0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E629D0
		Ram Offset 0x181e63bd0
		Virtual Method Slot: 13

	Method: UpdateLoadingData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E6A950
		Ram Offset 0x181e6bb50
		Virtual Method Slot: 65535

	Method: SetServerGameTag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E67000
		Ram Offset 0x181e68200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: RemoveServerGameTag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E65600
		Ram Offset 0x181e66800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: UpdatePlatformData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E6B430
		Ram Offset 0x181e6c630
		Virtual Method Slot: 65535

	Method: ReloadSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E652F0
		Ram Offset 0x181e664f0
		Virtual Method Slot: 65535

	Method: UpdateMetrics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E6AAF0
		Ram Offset 0x181e6bcf0
		Virtual Method Slot: 65535

	Method: GetProfilerData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5DC90
		Ram Offset 0x181e5ee90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: profilerDataCached
			Type: ProjectM.ServerBootstrapSystem/ProfilerData
			Default Value: 
	Method: OnAuthSessionResponse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5F230
		Ram Offset 0x181e60430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: response
			Type: ProjectM.Auth.AuthSessionResponseEnum
			Default Value: 
		Parameter 2:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
	Method: HandleAuthSessionResponses:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5DCE0
		Ram Offset 0x181e5eee0
		Virtual Method Slot: 65535

	Method: UpdateInGameDay:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E6A5E0
		Ram Offset 0x181e6b7e0
		Virtual Method Slot: 65535

	Method: UpdateActivityLevel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E69F90
		Ram Offset 0x181e6b190
		Virtual Method Slot: 65535

	Method: NetworkEventLogging:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5F060
		Ram Offset 0x181e60260
		Virtual Method Slot: 65535

	Method: HandleCreateCharacterEventInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5E330
		Ram Offset 0x181e5f530
		Virtual Method Slot: 65535

	Method: TryGetCryptSpawn:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E689D0
		Ram Offset 0x181e69bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: coffinEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetWaypointSpawn:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E68E50
		Ram Offset 0x181e6a050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: coffinEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: BeginSetupServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5AB60
		Ram Offset 0x181e5bd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameBootstrap
			Type: ProjectM.GameBootstrap
			Default Value: 
		Parameter 1:
			Name: runtimeSettings
			Type: ProjectM.ServerRuntimeSettings
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E670A0
		Ram Offset 0x181e682a0
		Virtual Method Slot: 65535

	Method: FinalizeSetupServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5CC30
		Ram Offset 0x181e5de30
		Virtual Method Slot: 65535

	Method: GetLoadToTargetWorldConfig:
		Accessibility: Private
		Return Type: ProjectM.LoadToTargetWorld
		File Offset 0x01E5DA00
		Ram Offset 0x181e5ec00
		Virtual Method Slot: 65535

	Method: OnGameDataInitialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E61F40
		Ram Offset 0x181e63140
		Virtual Method Slot: 65535

	Method: UpdateLatency:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E6A750
		Ram Offset 0x181e6b950
		Virtual Method Slot: 65535

	Method: OnConnectionApproval:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5F2C0
		Ram Offset 0x181e604c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: TryAuthenticate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E68500
		Ram Offset 0x181e69700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: version
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: ApproveClient:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E59E00
		Ram Offset 0x181e5b000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnection
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: version
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: platformId
			Type: System.UInt64
			Default Value: 
		Parameter 3:
			Name: isReconnect
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: connectedAsAdmin
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 6:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: primaryAddress
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
		Parameter 8:
			Name: secondaryAddress
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
	Method: OnUserConnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E62D90
		Ram Offset 0x181e63f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: GetEntitiesToEnableForInactiveCharacter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5D6E0
		Ram Offset 0x181e5e8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inactiveEntitiesToEnable
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveDisableFromEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E65500
		Ram Offset 0x181e66700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inactiveEntitiesToEnable
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: GetInactiveEntitiesToEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5D7E0
		Ram Offset 0x181e5e9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entities
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnUserDisconnected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E64420
		Ram Offset 0x181e65620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: connectionStatusReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 2:
			Name: extraData
			Type: System.String
			Default Value: 
	Method: CreateUserConnectedEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5BC70
		Ram Offset 0x181e5ce70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateUserDisconnectedEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5BDF0
		Ram Offset 0x181e5cff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SendClanStatusUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E65CB0
		Ram Offset 0x181e66eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnDataReceivedServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E61970
		Ram Offset 0x181e62b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: DeserializeReliableEventsPacketServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5BF70
		Ram Offset 0x181e5d170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: approvedUserIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: DeserializeUserStateSyncServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E5C540
		Ram Offset 0x181e5d740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: approvedUserIndex
			Type: System.Int32
			Default Value: 
	Method: SendPacketToUser:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01E66740
		Ram Offset 0x181e67940
		Virtual Method Slot: 14

		Parameter 0:
			Name: data
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: lengthBits
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: userIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: TryAuthenticate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E67560
		Ram Offset 0x181e68760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: defaultUserContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 2:
			Name: isReconnect
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: connectedAsAdmin
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: error
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 5:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 6:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ClearUserNetworkState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5B950
		Ram Offset 0x181e5cb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetCustomSpawnPosition:
		Accessibility: Public
		Return Type: System.Nullable`1<Unity.Mathematics.float3>
		File Offset 0x01E5D570
		Ram Offset 0x181e5e770
		Virtual Method Slot: 65535

	Method: GetCustomSpawnPosition:
		Accessibility: Public
		Return Type: System.Nullable`1<Unity.Mathematics.float3>
		File Offset 0x01E5D5B0
		Ram Offset 0x181e5e7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: editorSpawnChunkAccessor
			Type: SingletonAccessor`1<ProjectM.Terrain.EditorSpawnChunk>
			Default Value: 
	Method: SpawnCharacter:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01E67170
		Ram Offset 0x181e68370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: prefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: customSpawnPosition
			Type: System.Nullable`1<Unity.Mathematics.float3>
			Default Value: 
		Parameter 4:
			Name: previousCharacter
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: fadeOutEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: spawnLocationIndex
			Type: System.Int32
			Default Value: -1
		Parameter 7:
			Name: customization
			Type: ProjectM.CustomizationFeatures
			Default Value: 
		Parameter 8:
			Name: coffinEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 9:
			Name: pvpProtectionBuff
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: RespawnCharacter:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01E656A0
		Ram Offset 0x181e668a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: customSpawnLocation
			Type: System.Nullable`1<Unity.Mathematics.float3>
			Default Value: 
		Parameter 3:
			Name: previousCharacter
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: fadeOutEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: spawnLocationIndex
			Type: System.Int32
			Default Value: -1
	Method: RespawnCharacter:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01E657F0
		Ram Offset 0x181e669f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: characterPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 5:
			Name: customSpawnLocation
			Type: System.Nullable`1<Unity.Mathematics.float3>
			Default Value: 
		Parameter 6:
			Name: previousCharacter
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: fadeOutEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: spawnLocationIndex
			Type: System.Int32
			Default Value: -1
		Parameter 9:
			Name: spawnLocationIcon
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: SpawnFadeToBlackEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01E673A0
		Ram Offset 0x181e685a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: playerEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Kick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5ED30
		Ram Offset 0x181e5ff30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
	Method: SendRevealedMapData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E669C0
		Ram Offset 0x181e67bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: SendDiscoveredMapZones:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E66130
		Ram Offset 0x181e67330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: SendClaimedAchievements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E65980
		Ram Offset 0x181e66b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: SendInitialUnlockedProgressionEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E664C0
		Ram Offset 0x181e676c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E66E60
		Ram Offset 0x181e68060
		Virtual Method Slot: 16

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5C830
		Ram Offset 0x181e5da30
		Virtual Method Slot: 17

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E6B7F0
		Ram Offset 0x181e6c9f0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E5FC70
		Ram Offset 0x181e60e70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdatePlatformData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E69DC0
		Ram Offset 0x181e6afc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateActivityLevel_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E69940
		Ram Offset 0x181e6ab40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindDunleyPolygon_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E690A0
		Ram Offset 0x181e6a2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateActivityLevel_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E69AD0
		Ram Offset 0x181e6acd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForNetworkEventLogging_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E69230
		Ram Offset 0x181e6a430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnGameDataInitialized_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E693C0
		Ram Offset 0x181e6a5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateLatency_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E69C60
		Ram Offset 0x181e6ae60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUserDisconnected_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E69520
		Ram Offset 0x181e6a720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryAuthenticate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E69680
		Ram Offset 0x181e6a880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryAuthenticate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E697E0
		Ram Offset 0x181e6a9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateActivityLevel_LambdaJob0_RunWithoutJobSystem_0000036F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5EC90
		Ram Offset 0x181e5fe90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindDunleyPolygon_RunWithoutJobSystem_00000378$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5EB00
		Ram Offset 0x181e5fd00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateActivityLevel_LambdaJob2_RunWithoutJobSystem_00000381$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5ECE0
		Ram Offset 0x181e5fee0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnGameDataInitialized_LambdaJob0_RunWithoutJobSystem_00000393$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5EB50
		Ram Offset 0x181e5fd50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUserDisconnected_LambdaJob0_RunWithoutJobSystem_000003A5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5EBA0
		Ram Offset 0x181e5fda0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindClanMembers_RunWithoutJobSystem_000003AD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5EAB0
		Ram Offset 0x181e5fcb0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TryAuthenticate_LambdaJob0_RunWithoutJobSystem_000003B4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5EBF0
		Ram Offset 0x181e5fdf0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TryAuthenticate_LambdaJob1_RunWithoutJobSystem_000003BD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E5EC40
		Ram Offset 0x181e5fe40
		Virtual Method Slot: 65535
