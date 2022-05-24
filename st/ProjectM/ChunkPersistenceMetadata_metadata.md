Type: ProjectM.ChunkPersistenceMetadata:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ChunkBitStartPos
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ChunkBitSize
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486ABC0
		Ram Offset 0x18486b7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.ChunkPersistenceMetadata
		File Offset 0x049B6820
		Ram Offset 0x1849b7420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 