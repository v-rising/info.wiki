Type: Stunlock.Network.Lidgren.LidgrenServer:
	Base Class: 
		System.Object

	Interfaces:
		Stunlock.Network.IServerTransportLayer

	Nested Types:
		Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup

	Field: _NetworkStats
		Type: Stunlock.Network.Lidgren.ServerNetworkData
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _NetServer
		Type: Lidgren.Network.NetServer
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _IncomingMessages
		Type: System.Collections.Generic.List`1<Lidgren.Network.NetIncomingMessage>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _NetConnectionLookup
		Type: Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _Port
		Type: System.UInt16
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _PublicIP
		Type: System.String
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _ReceiveBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <Callbacks>k__BackingField
		Type: Stunlock.Network.ServerTransportCallbacks
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: get_Callbacks:
		Accessibility: Public
		Return Type: Stunlock.Network.ServerTransportCallbacks
		File Offset 0x0365C7F0
		Ram Offset 0x18365d9f0
		Virtual Method Slot: 16

	Method: set_Callbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365C910
		Ram Offset 0x18365db10
		Virtual Method Slot: 4

		Parameter 0:
			Name: value
			Type: Stunlock.Network.ServerTransportCallbacks
			Default Value: 
	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x02644740
		Ram Offset 0x182645940
		Virtual Method Slot: 5

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: get_ConnectionsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E96980
		Ram Offset 0x185e97b80
		Virtual Method Slot: 7

	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ServerTransportStats
		File Offset 0x05E95820
		Ram Offset 0x185e96a20
		Virtual Method Slot: 8

	Method: GetConnectAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E956E0
		Ram Offset 0x185e968e0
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
		File Offset 0x05E96610
		Ram Offset 0x185e97810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: appIdentifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: publicIP
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: bindAddress
			Type: System.Net.IPAddress
			Default Value: 
		Parameter 3:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 4:
			Name: simulationData
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E965A0
		Ram Offset 0x185e977a0
		Virtual Method Slot: 11

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x05E962A0
		Ram Offset 0x185e974a0
		Virtual Method Slot: 10

		Parameter 0:
			Name: connectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
		Parameter 1:
			Name: netBufferOut
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 2:
			Name: reliable
			Type: System.Boolean
			Default Value: 
	Method: ReadMessages:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E95F40
		Ram Offset 0x185e97140
		Virtual Method Slot: 65535

	Method: OnStatusChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E95B10
		Ram Offset 0x185e96d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: OnDataReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E95900
		Ram Offset 0x185e96b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: Lidgren.Network.NetIncomingMessage
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E96520
		Ram Offset 0x185e97720
		Virtual Method Slot: 12

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: Disconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E955E0
		Ram Offset 0x185e967e0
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
		File Offset 0x05E95750
		Ram Offset 0x185e96950
		Virtual Method Slot: 14

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 
	Method: IsConnected:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E95830
		Ram Offset 0x185e96a30
		Virtual Method Slot: 15

		Parameter 0:
			Name: netConnectionId
			Type: Stunlock.Network.NetConnectionId
			Default Value: 