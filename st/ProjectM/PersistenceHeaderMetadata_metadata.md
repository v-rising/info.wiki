Type: ProjectM.PersistenceHeaderMetadata:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.PersistenceHeaderMetadata/DeserializationResult

	Field: SerializationFormatVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PersistenceVersion
		Type: ProjectM.PersistenceVersion
		Offset in Defining Type: 0x4
		Has Default: False

	Field: GameVersion
		Type: GameVersion
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ApplicationType
		Type: ProjectM.ApplicationType
		Offset in Defining Type: 0x14
		Has Default: False

	Field: PrefabConversionMethod
		Type: ProjectM.PrefabConversionMethod
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.PersistenceHeaderMetadata/DeserializationResult
		File Offset 0x04B733B0
		Ram Offset 0x184b73fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.PersistenceHeaderMetadata
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B73460
		Ram Offset 0x184b74060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.PersistenceHeaderMetadata
			Default Value: 