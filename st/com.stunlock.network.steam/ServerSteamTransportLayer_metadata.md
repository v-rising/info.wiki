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
		File Offset 0x0446EB80
		Ram Offset 0x18446f780
		Virtual Method Slot: 16

	Method: set_Callbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446EC00
		Ram Offset 0x18446f800
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: Stunlock.Network.ServerTransportCallbacks
			Default Value: 
	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x0446EBF0
		Ram Offset 0x18446f7f0
		Virtual Method Slot: 5

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446EC20
		Ram Offset 0x18446f820
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: get_ConnectionsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0446EBA0
		Ram Offset 0x18446f7a0
		Virtual Method Slot: 7

	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ServerTransportStats
		File Offset 0x0446CC60
		Ram Offset 0x18446d860
		Virtual Method Slot: 8

	Method: GetConnectAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446C960
		Ram Offset 0x18446d560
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
		File Offset 0x0446E1A0
		Ram Offset 0x18446eda0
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
		File Offset 0x0446D0A0
		Ram Offset 0x18446dca0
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
		File Offset 0x0446DFE0
		Ram Offset 0x18446ebe0
		Virtual Method Slot: 11

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: UpdateStatistics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446DD20
		Ram Offset 0x18446e920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: UpdateServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446D7D0
		Ram Offset 0x18446e3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socket
			Type: Stunlock.Network.Steam.Wrapper.SteamListenSocket
			Default Value: 
	Method: ProcessNewMessages:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446CD20
		Ram Offset 0x18446d920
		Virtual Method Slot: 65535

	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446D420
		Ram Offset 0x18446e020
		Virtual Method Slot: 12

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: CloseConnection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446C650
		Ram Offset 0x18446d250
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
		File Offset 0x0446C7B0
		Ram Offset 0x18446d3b0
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
		File Offset 0x0446CB50
		Ram Offset 0x18446d750
		Virtual Method Slot: 14

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: IsConnected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0446CC70
		Ram Offset 0x18446d870
		Virtual Method Slot: 15

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: TryGetSteamNetConnectionID:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0446D690
		Ram Offset 0x18446e290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: steamId
			Type: Stunlock.Network.Steam.SteamNetConnectionId
			Default Value: 