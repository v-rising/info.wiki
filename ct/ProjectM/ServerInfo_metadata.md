Type: ProjectM.Network.ServerInfo:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: IPEndPoint
		Type: System.Net.IPEndPoint
		Offset in Defining Type: 0x0
		Has Default: False

	Method: TryCreate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02120E20
		Ram Offset 0x182122020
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
			Name: output
			Type: ProjectM.Network.ServerInfo
			Default Value: 