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
		File Offset 0x05E9B280
		Ram Offset 0x185e9c480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: peer
			Type: Lidgren.Network.NetPeer
			Default Value: 
	Method: Discover:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x05E9AC50
		Ram Offset 0x185e9be50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: peer
			Type: Lidgren.Network.NetPeer
			Default Value: 
	Method: CheckForDiscoveryTimeout:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x05E9AAC0
		Ram Offset 0x185e9bcc0
		Virtual Method Slot: 65535

	Method: ExtractServiceUrl:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x05E9AE00
		Ram Offset 0x185e9c000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resp
			Type: System.String
			Default Value: 
	Method: CombineUrls:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x05E9AB30
		Ram Offset 0x185e9bd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gatewayURL
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: subURL
			Type: System.String
			Default Value: 