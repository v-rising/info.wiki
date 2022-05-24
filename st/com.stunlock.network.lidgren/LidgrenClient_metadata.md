Type: Stunlock.Network.Lidgren.LidgrenClient:
	Base Class: 
		System.Object

	Interfaces:
		Stunlock.Network.IClientTransportLayer

	Field: _NetClient
		Type: Lidgren.Network.NetClient
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _NetworkData
		Type: Stunlock.Network.Lidgren.ClientNetworkData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ReconnectEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _LastConnectionData
		Type: Stunlock.Network.ClientConnectData
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _CachedServerIp
		Type: System.Net.IPEndPoint
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _CachedServerIpAsString
		Type: System.String
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _ReceiveBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _HailMessageBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <Callbacks>k__BackingField
		Type: Stunlock.Network.ClientTransportCallbacks
		Offset in Defining Type: 0x120
		Has Default: False

	Method: get_Callbacks:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportCallbacks
		File Offset 0x045757B0
		Ram Offset 0x1845763b0
		Virtual Method Slot: 14

	Method: set_Callbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04575980
		Ram Offset 0x184576580
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: Stunlock.Network.ClientTransportCallbacks
			Default Value: 
	Method: get_ConnectionData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectData
		File Offset 0x045757D0
		Ram Offset 0x1845763d0
		Virtual Method Slot: 5

	Method: get_Latency:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04575810
		Ram Offset 0x184576410
		Virtual Method Slot: 65535

	Method: get_ServerIP:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04575870
		Ram Offset 0x184576470
		Virtual Method Slot: 65535

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x00E0A610
		Ram Offset 0x180e0b210
		Virtual Method Slot: 6

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 7

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045755F0
		Ram Offset 0x1845761f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: appIdentifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: maximumHandshakeAttempts
			Type: System.Int32
			Default Value: 10
		Parameter 2:
			Name: connectionTimeout
			Type: System.Single
			Default Value: 30
		Parameter 3:
			Name: simulationData
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportStats
		File Offset 0x0446CC60
		Ram Offset 0x18446d860
		Virtual Method Slot: 8

	Method: Connect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04574A60
		Ram Offset 0x184575660
		Virtual Method Slot: 10

		Parameter 0:
			Name: connectData
			Type: Stunlock.Network.ClientConnectData
			Default Value: 
	Method: Reconnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04574BD0
		Ram Offset 0x1845757d0
		Virtual Method Slot: 11

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045753F0
		Ram Offset 0x184575ff0
		Virtual Method Slot: 12

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x04575190
		Ram Offset 0x184575d90
		Virtual Method Slot: 9

		Parameter 0:
			Name: netBufferOut
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: ReadMessages:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04574ED0
		Ram Offset 0x184575ad0
		Virtual Method Slot: 65535

	Method: OnStatusChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04574E00
		Ram Offset 0x184575a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: OnDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04574C20
		Ram Offset 0x184575820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04575350
		Ram Offset 0x184575f50
		Virtual Method Slot: 13

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 