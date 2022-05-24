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
		File Offset 0x0365C860
		Ram Offset 0x18365da60
		Virtual Method Slot: 14

	Method: set_Callbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C950
		Ram Offset 0x18365db50
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: Stunlock.Network.ClientTransportCallbacks
			Default Value: 
	Method: get_ConnectionData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectData
		File Offset 0x05D744C0
		Ram Offset 0x185d756c0
		Virtual Method Slot: 5

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x01BCB8C0
		Ram Offset 0x181bccac0
		Virtual Method Slot: 6

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F528F0
		Ram Offset 0x183f53af0
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D741B0
		Ram Offset 0x185d753b0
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
		File Offset 0x05D72A80
		Ram Offset 0x185d73c80
		Virtual Method Slot: 8

	Method: GetConnectionState:
		Accessibility: Private
		Return Type: Steamworks.ESteamNetworkingConnectionState
		File Offset 0x05D729E0
		Ram Offset 0x185d73be0
		Virtual Method Slot: 65535

	Method: GetLatency:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x05D72A30
		Ram Offset 0x185d73c30
		Virtual Method Slot: 65535

	Method: GetServerIP:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x05D72A90
		Ram Offset 0x185d73c90
		Virtual Method Slot: 65535

	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x05D732F0
		Ram Offset 0x185d744f0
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
		File Offset 0x05D72120
		Ram Offset 0x185d73320
		Virtual Method Slot: 10

		Parameter 0:
			Name: connectData
			Type: Stunlock.Network.ClientConnectData
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D72850
		Ram Offset 0x185d73a50
		Virtual Method Slot: 11

		Parameter 0:
			Name: endReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D73B40
		Ram Offset 0x185d74d40
		Virtual Method Slot: 12

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: OnStatusChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D72CD0
		Ram Offset 0x185d73ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newState
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: OnDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D72B80
		Ram Offset 0x185d73d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Stunlock.Network.Steam.Wrapper.NetMessage
			Default Value: 
	Method: UpdateStatistics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D73860
		Ram Offset 0x185d74a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D735B0
		Ram Offset 0x185d747b0
		Virtual Method Slot: 13

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: <.ctor>b__23_0:
		Accessibility: Private
		Return Type: Unity.Collections.NativeArray`1<System.Byte>
		File Offset 0x05D737F0
		Ram Offset 0x185d749f0
		Virtual Method Slot: 65535
