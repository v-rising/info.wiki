Type: Stunlock.Network.Steam.ServerSteamTransportLayer:
	Base Class: 
		System.Object

	Interfaces:
		Stunlock.Network.IServerTransportLayer

	Nested Types:
		Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData

	Field: _PublicIP
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Port
		Type: System.UInt16
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _FakeIP
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _FakePort
		Type: System.UInt16
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerSteamID
		Type: Steamworks.CSteamID
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _NetworkStats
		Type: Stunlock.Network.Steam.ServerStatisticsTracker
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SocketIPv4
		Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _SocketSDR
		Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _ServerMessages
		Type: Stunlock.Network.Steam.Wrapper.MessageHandler
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _ActiveConnections
		Type: System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <Callbacks>k__BackingField
		Type: Stunlock.Network.ServerTransportCallbacks
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <SimulatedLatency>k__BackingField
		Type: Stunlock.Network.SimulationData
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: get_Callbacks:
		Accessibility: Public
		Return Type: Stunlock.Network.ServerTransportCallbacks
		File Offset 0x0365BF60
		Ram Offset 0x18365d160
		Virtual Method Slot: 16

	Method: set_Callbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BFB0
		Ram Offset 0x18365d1b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: Stunlock.Network.ServerTransportCallbacks
			Default Value: 
	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x029DF800
		Ram Offset 0x1829e0a00
		Virtual Method Slot: 5

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029DF8E0
		Ram Offset 0x1829e0ae0
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: get_ConnectionsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05D78190
		Ram Offset 0x185d79390
		Virtual Method Slot: 7

	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ServerTransportStats
		File Offset 0x05D76270
		Ram Offset 0x185d77470
		Virtual Method Slot: 8

	Method: GetConnectAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D75F70
		Ram Offset 0x185d77170
		Virtual Method Slot: 9

		Parameter 0:
			Name: primary
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
		Parameter 1:
			Name: secondary
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D777B0
		Ram Offset 0x185d789b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: publicIP
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: bindAddress
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: openSocketIPv4
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: openSocketP2P
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: simulationData
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x05D766B0
		Ram Offset 0x185d778b0
		Virtual Method Slot: 10

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: message
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 2:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D775F0
		Ram Offset 0x185d787f0
		Virtual Method Slot: 11

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: UpdateStatistics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D77330
		Ram Offset 0x185d78530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: UpdateServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D76DE0
		Ram Offset 0x185d77fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socket
			Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
			Default Value: 
	Method: ProcessNewMessages:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D76330
		Ram Offset 0x185d77530
		Virtual Method Slot: 65535

	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D76A30
		Ram Offset 0x185d77c30
		Virtual Method Slot: 12

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: CloseConnection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D75C60
		Ram Offset 0x185d76e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionData
			Type: Stunlock.Network.Steam.ServerSteamTransportLayer/ConnectionData
			Default Value: 
		Parameter 1:
			Name: notifyRemoteReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 2:
			Name: enableLinger
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: debugMessage
			Type: System.String
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D75DC0
		Ram Offset 0x185d76fc0
		Virtual Method Slot: 13

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 2:
			Name: extraMessage
			Type: System.String
			Default Value: 
	Method: GetLatency:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x05D76160
		Ram Offset 0x185d77360
		Virtual Method Slot: 14

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: IsConnected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D76280
		Ram Offset 0x185d77480
		Virtual Method Slot: 15

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: TryGetSteamNetConnectionID:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05D76CA0
		Ram Offset 0x185d77ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: steamId
			Type: Stunlock.Network.Steam.SteamNetConnectionId
			Default Value: 