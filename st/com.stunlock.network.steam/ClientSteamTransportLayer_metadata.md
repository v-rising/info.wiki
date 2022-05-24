Type: Stunlock.Network.Steam.ClientSteamTransportLayer:
	Base Class: 
		System.Object

	Interfaces:
		Stunlock.Network.IClientTransportLayer

	Nested Types:
		Stunlock.Network.Steam.ClientSteamTransportLayer/<>c

	Field: _SimulationData
		Type: Stunlock.Network.SimulationData
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _NetClient
		Type: Stunlock.Network.Steam.Wrapper.SteamNetworkingClient
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _LastConnectData
		Type: Stunlock.Network.ClientConnectData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _BufferPool
		Type: Stunlock.Network.Steam.SimpleObjectPool`1<Unity.Collections.NativeArray`1<System.Byte>>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _BufferSize
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _ClientTransportStats
		Type: Stunlock.Network.ClientTransportStats
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _LastSentMessages
		Type: System.Int32
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _LastReceivedMessages
		Type: System.Int32
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: _NextStatsUpdate
		Type: System.Double
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _TotalMessagesSent
		Type: System.Int32
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _TotalMessagesReceived
		Type: System.Int32
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: _TempLargestMessageSizeReceivedPerSecond
		Type: System.Int32
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _TempLargestMessageSizeSentPerSecond
		Type: System.Int32
		Offset in Defining Type: 0xEC
		Has Default: False

	Field: _CachedServerIP
		Type: Stunlock.Network.Steam.Wrapper.ConvertedIP
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <Callbacks>k__BackingField
		Type: Stunlock.Network.ClientTransportCallbacks
		Offset in Defining Type: 0x100
		Has Default: False

	Method: get_Callbacks:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportCallbacks
		File Offset 0x0446AE70
		Ram Offset 0x18446ba70
		Virtual Method Slot: 14

	Method: set_Callbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446AEC0
		Ram Offset 0x18446bac0
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: Stunlock.Network.ClientTransportCallbacks
			Default Value: 
	Method: get_ConnectionData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectData
		File Offset 0x0446AE90
		Ram Offset 0x18446ba90
		Virtual Method Slot: 5

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x00B5F7B0
		Ram Offset 0x180b603b0
		Virtual Method Slot: 6

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025A96B0
		Ram Offset 0x1825aa2b0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446AB60
		Ram Offset 0x18446b760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferSize
			Type: System.Int32
			Default Value: 32768
		Parameter 1:
			Name: simulationData
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportStats
		File Offset 0x04469430
		Ram Offset 0x18446a030
		Virtual Method Slot: 8

	Method: GetConnectionState:
		Accessibility: Private
		Return Type: Steamworks.ESteamNetworkingConnectionState
		File Offset 0x04469390
		Ram Offset 0x184469f90
		Virtual Method Slot: 65535

	Method: GetLatency:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x044693E0
		Ram Offset 0x184469fe0
		Virtual Method Slot: 65535

	Method: GetServerIP:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04469440
		Ram Offset 0x18446a040
		Virtual Method Slot: 65535

	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x04469CA0
		Ram Offset 0x18446a8a0
		Virtual Method Slot: 9

		Parameter 0:
			Name: message
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: Connect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04468AD0
		Ram Offset 0x1844696d0
		Virtual Method Slot: 10

		Parameter 0:
			Name: connectData
			Type: Stunlock.Network.ClientConnectData
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04469200
		Ram Offset 0x184469e00
		Virtual Method Slot: 11

		Parameter 0:
			Name: endReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446A4F0
		Ram Offset 0x18446b0f0
		Virtual Method Slot: 12

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: OnStatusChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04469680
		Ram Offset 0x18446a280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newState
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: OnDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04469530
		Ram Offset 0x18446a130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Stunlock.Network.Steam.Wrapper.NetMessage
			Default Value: 
	Method: UpdateStatistics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446A210
		Ram Offset 0x18446ae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04469F60
		Ram Offset 0x18446ab60
		Virtual Method Slot: 13

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: <.ctor>b__23_0:
		Accessibility: Private
		Return Type: Unity.Collections.NativeArray`1<System.Byte>
		File Offset 0x0446A1A0
		Ram Offset 0x18446ada0
		Virtual Method Slot: 65535
