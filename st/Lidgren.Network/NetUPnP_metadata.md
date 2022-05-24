Type: Lidgren.Network.NetUPnP:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: c_discoveryTimeOutMillis
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1000

	Field: m_serviceUrl
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_serviceName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_peer
		Type: Lidgren.Network.NetPeer
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_discoveryComplete
		Type: System.Threading.ManualResetEvent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_discoveryResponseDeadline
		Type: System.Double
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_status
		Type: Lidgren.Network.UPnPStatus
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04580AF0
		Ram Offset 0x1845816f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: peer
			Type: Lidgren.Network.NetPeer
			Default Value: 
	Method: Discover:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x045804C0
		Ram Offset 0x1845810c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: peer
			Type: Lidgren.Network.NetPeer
			Default Value: 
	Method: CheckForDiscoveryTimeout:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04580330
		Ram Offset 0x184580f30
		Virtual Method Slot: 65535

	Method: ExtractServiceUrl:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04580670
		Ram Offset 0x184581270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resp
			Type: System.String
			Default Value: 
	Method: CombineUrls:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x045803A0
		Ram Offset 0x184580fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gatewayURL
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: subURL
			Type: System.String
			Default Value: 