Type: ProjectM.Compatibility.PersistenceCompatibility:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryCreateHeader:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B72BE0
		Ram Offset 0x184b737e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: applicationType
			Type: ProjectM.ApplicationType
			Default Value: 
		Parameter 2:
			Name: targetPath
			Type: System.String
			Default Value: 
	Method: LoadHeader:
		Accessibility: Public
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData
		File Offset 0x04B72360
		Ram Offset 0x184b72f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Byte[]
			Default Value: 
	Method: LoadHeader:
		Accessibility: Public
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData
		File Offset 0x04B72340
		Ram Offset 0x184b72f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPath
			Type: System.String
			Default Value: 
	Method: LoadHeader:
		Accessibility: Private
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData
		File Offset 0x04B723C0
		Ram Offset 0x184b72fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: streamReader
			Type: System.IO.Stream
			Default Value: 
	Method: TryCreateGameDataCollection:
		Accessibility: Private
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData/GameDataCollection
		File Offset 0x04B72620
		Ram Offset 0x184b73220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: GetPrefabInformations:
		Accessibility: Private
		Return Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID, ProjectM.Compatibility.PersistenceCompatibilityData/PrefabInformation>
		File Offset 0x04B71E50
		Ram Offset 0x184b72a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: prefabNameMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Collections.FixedString128>
			Default Value: 
		Parameter 3:
			Name: excludeComponentTypes
			Type: Unity.Collections.NativeBitArray
			Default Value: 
		Parameter 4:
			Name: nonPersistentRequiredComponents
			Type: System.Collections.Generic.HashSet`1<System.Int32>
			Default Value: 
	Method: CreateComponentInformation:
		Accessibility: Private
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData/ComponentInformation
		File Offset 0x04B71A60
		Ram Offset 0x184b72660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: persistent
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: typeInfo
			Type: Unity.Entities.TypeManager/TypeInfo
			Default Value: 
	Method: GetTypeIdentifier:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04B722C0
		Ram Offset 0x184b72ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeInfo
			Type: Unity.Entities.TypeManager/TypeInfo
			Default Value: 
	Method: CreateEntityArchetype:
		Accessibility: Private
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
		File Offset 0x04B71AD0
		Ram Offset 0x184b726d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: excludeComponentTypes
			Type: Unity.Collections.NativeBitArray
			Default Value: 
		Parameter 3:
			Name: nonPersistentRequiredComponents
			Type: System.Collections.Generic.HashSet`1<System.Int32>
			Default Value: 
	Method: TryCreateWorldData:
		Accessibility: Private
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityData/WorldData
		File Offset 0x04B72E70
		Ram Offset 0x184b73a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 