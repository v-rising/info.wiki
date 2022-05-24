Type: ProjectM.PersistentComponentMetadata:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: StableTypeHash
		Type: System.UInt64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ComponentSize
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SavedTypeIndex
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A424B0
		Ram Offset 0x184a430b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.PersistentComponentMetadata
		File Offset 0x04A42450
		Ram Offset 0x184a43050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 