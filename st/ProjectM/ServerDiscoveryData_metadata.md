Type: ProjectM.Network.ServerDiscoveryData:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.Network.ServerDiscoveryData/V1

	Static Field: VERSION
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: BUFFER_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1024

	Field: HasData
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Data
		Type: ProjectM.Network.ServerDiscoveryData/V1
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Address
		Type: System.String
		Offset in Defining Type: 0x808
		Has Default: False

	Field: Port
		Type: System.Int32
		Offset in Defining Type: 0x810
		Has Default: False

	Field: LatencySeconds
		Type: System.Single
		Offset in Defining Type: 0x814
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048C68C0
		Ram Offset 0x1848c74c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048C67C0
		Ram Offset 0x1848c73c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: server
			Type: ProjectM.Network.ServerDiscoveryData
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048C6900
		Ram Offset 0x1848c7500
		Virtual Method Slot: 3
