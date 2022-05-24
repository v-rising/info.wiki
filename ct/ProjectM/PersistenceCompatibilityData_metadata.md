Type: ProjectM.Compatibility.PersistenceCompatibilityData:
	Base Class: 
		System.Object

	Interfaces:
		ProjectM.Compatibility.IPersistenceCompatibilityComparable`1<ProjectM.Compatibility.PersistenceCompatibilityData>
		ProjectM.Compatibility.IPersistenceCompatibilityData

	Nested Types:
		ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection
		ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation
		ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation
		ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
		ProjectM.Compatibility.PersistenceCompatibilityData/WorldData
		ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData
		ProjectM.Compatibility.PersistenceCompatibilityData/<>c

	Static Field: CurrentHeaderVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: HeaderVersion
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ApplicationType
		Type: ProjectM.ApplicationType
		Offset in Defining Type: 0x14
		Has Default: False

	Field: GameData
		Type: ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: World
		Type: ProjectM.Compatibility.PersistenceCompatibilityData/WorldData
		Offset in Defining Type: 0x30
		Has Default: False

	Method: SerializeHeader:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AD0B10
		Ram Offset 0x182ad1d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: compatibilityData
			Type: ProjectM.Compatibility.PersistenceCompatibilityData
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
	Method: SerializeGameDataCollection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ACFE60
		Ram Offset 0x182ad1060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameData
			Type: ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
	Method: SerializeEntityArchetype:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ACFC90
		Ram Offset 0x182ad0e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
		Parameter 1:
			Name: persistentEntityArchetype
			Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
			Default Value: 
		Parameter 2:
			Name: componentIdToCompressedIndex
			Type: System.Collections.Generic.Dictionary`2<System.String, System.Int32>
			Default Value: 
	Method: SerializeWorldData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AD0B90
		Ram Offset 0x182ad1d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldData
			Type: ProjectM.Compatibility.PersistenceCompatibilityData/WorldData
			Default Value: 
		Parameter 1:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
	Method: DeserializeHeader:
		Accessibility: Public
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData
		File Offset 0x02ACF6A0
		Ram Offset 0x182ad08a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reader
			Type: System.IO.BinaryReader
			Default Value: 
	Method: DeserializeGameDataCollection:
		Accessibility: Private
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection
		File Offset 0x02ACF0C0
		Ram Offset 0x182ad02c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reader
			Type: System.IO.BinaryReader
			Default Value: 
	Method: DeserializeEntityArchetype:
		Accessibility: Private
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
		File Offset 0x02ACEE50
		Ram Offset 0x182ad0050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reader
			Type: System.IO.BinaryReader
			Default Value: 
		Parameter 1:
			Name: componentIndexToName
			Type: System.Collections.Generic.Dictionary`2<System.Int32, System.String>
			Default Value: 
	Method: DeserializeWorldData:
		Accessibility: Private
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData/WorldData
		File Offset 0x02ACF7B0
		Ram Offset 0x182ad09b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reader
			Type: System.IO.BinaryReader
			Default Value: 
	Method: GetName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02ACFC60
		Ram Offset 0x182ad0e60
		Virtual Method Slot: 5

	Method: CanLoadSaveFrom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ACEC60
		Ram Offset 0x182acfe60
		Virtual Method Slot: 4

		Parameter 0:
			Name: previousVersion
			Type: ProjectM.Compatibility.PersistenceCompatibilityData
			Default Value: 
		Parameter 1:
			Name: checker
			Type: ProjectM.Compatibility.PersistenceCompatibilityChecker
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
