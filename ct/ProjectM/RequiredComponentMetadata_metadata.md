Type: ProjectM.RequiredComponentMetadata:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: TypeFullName
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SavedTypeIndex
		Type: System.Int32
		Offset in Defining Type: 0x200
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C2F70
		Ram Offset 0x1825c4170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.RequiredComponentMetadata
		File Offset 0x025C2E40
		Ram Offset 0x1825c4040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 