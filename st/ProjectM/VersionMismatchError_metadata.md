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
		File Offset 0x04A95120
		Ram Offset 0x184a95d20
		Virtual Method Slot: 65535

	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.Network.VersionMismatchError
		File Offset 0x04A95030
		Ram Offset 0x184a95c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.String
			Default Value: 