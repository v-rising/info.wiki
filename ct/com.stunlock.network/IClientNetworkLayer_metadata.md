Type: Stunlock.Network.IClientNetworkLayer:
	Base Class: 
		

	Interfaces:

	Method: get_ConnectState:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectState
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

	Method: get_ConnectionData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientConnectData
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

	Method: get_SimulatedLatency:
		Accessibility: Public
		Return Type: Stunlock.Network.SimulationData
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 2

	Method: set_SimulatedLatency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 3

		Parameter 0:
			Name: value
			Type: Stunlock.Network.SimulationData
			Default Value: 
	Method: GetNetworkData:
		Accessibility: Public
		Return Type: Stunlock.Network.ClientTransportStats
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: SendMessage:
		Accessibility: Public
		Return Type: Stunlock.Network.StunNetSendResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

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
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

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
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 9

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: SendLoadingComplete:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 10
