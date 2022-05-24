Type: ProjectM.Network.VersionMismatchError:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ServerVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ClientVersion
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x026E61F0
		Ram Offset 0x1826e73f0
		Virtual Method Slot: 65535

	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.Network.VersionMismatchError
		File Offset 0x026E6100
		Ram Offset 0x1826e7300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.String
			Default Value: 