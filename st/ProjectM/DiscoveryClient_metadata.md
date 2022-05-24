Type: ProjectM.Network.DiscoveryClient:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: VERSION
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Field: _NetClient
		Type: Lidgren.Network.NetClient
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _SendTime
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FoundServers
		Type: System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D4B80
		Ram Offset 0x1849d5780
		Virtual Method Slot: 65535

	Method: ClearFoundServers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D3FB0
		Ram Offset 0x1849d4bb0
		Virtual Method Slot: 65535

	Method: SendDiscoverMessages:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D4000
		Ram Offset 0x1849d4c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.Nullable`1<System.UInt64>
			Default Value: 
	Method: SendDiscoveryMessages:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D4130
		Ram Offset 0x1849d4d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverList
			Type: System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>
			Default Value: 
		Parameter 1:
			Name: discoverLocalPeers
			Type: System.Boolean
			Default Value: False
		Parameter 2:
			Name: clearFoundServers
			Type: System.Boolean
			Default Value: False
		Parameter 3:
			Name: platformId
			Type: System.Nullable`1<System.UInt64>
			Default Value: 
		Parameter 4:
			Name: clearRequestedServers
			Type: System.Boolean
			Default Value: False
	Method: TryGetServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049D4580
		Ram Offset 0x1849d5180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ip
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: serverData
			Type: ProjectM.Network.ServerDiscoveryData
			Default Value: 
	Method: TryGetServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049D46A0
		Ram Offset 0x1849d52a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ipAdress
			Type: System.Net.IPAddress
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: serverData
			Type: ProjectM.Network.ServerDiscoveryData
			Default Value: 
	Method: TryGetServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049D4510
		Ram Offset 0x1849d5110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ipEndPoint
			Type: System.Net.IPEndPoint
			Default Value: 
		Parameter 1:
			Name: serverData
			Type: ProjectM.Network.ServerDiscoveryData
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D4750
		Ram Offset 0x1849d5350
		Virtual Method Slot: 65535

	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D44B0
		Ram Offset 0x1849d50b0
		Virtual Method Slot: 65535
