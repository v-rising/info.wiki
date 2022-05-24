Type: ProjectM.LoadPersistenceSystemV2:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.LoadPersistenceSystemV2/<>c

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LoadedFromSaveDataQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _WaitSomeFramesBeforeInitOnStartup
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _LoadedBehaviourTreesQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_26
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_27
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049EA330
		Ram Offset 0x1849eaf30
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049EA520
		Ram Offset 0x1849eb120
		Virtual Method Slot: 13

	Method: ConvertReferredPrefabsOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E58E0
		Ram Offset 0x1849e64e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: header
			Type: ProjectM.DeserializationJobData/HeaderData
			Default Value: 
	Method: ResetLoadedPersistenceForTest:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049ECCA0
		Ram Offset 0x1849ed8a0
		Virtual Method Slot: 65535

	Method: SetLoadState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049ECEC0
		Ram Offset 0x1849edac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadState
			Type: ProjectM.ServerStartupState/State
			Default Value: 
	Method: TryReadHeaderMetadata:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049EDE00
		Ram Offset 0x1849eea00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: headerMetadata
			Type: ProjectM.PersistenceHeaderMetadata
			Default Value: 
		Parameter 2:
			Name: headerBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: DeserializeHeader:
		Accessibility: Private
		Return Type: ProjectM.DeserializationJobData/HeaderData
		File Offset 0x049E78C0
		Ram Offset 0x1849e84c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerMetadata
			Type: ProjectM.PersistenceHeaderMetadata
			Default Value: 
		Parameter 1:
			Name: headerBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 2:
			Name: oldTypeIndexToNewTypeIndex
			Type: System.Collections.Generic.Dictionary`2<System.Int32, System.Int32>
			Default Value: 
	Method: BuildComponentNameLookup:
		Accessibility: Private
		Return Type: System.Collections.Generic.Dictionary`2<Unity.Collections.FixedString512, System.Int32>
		File Offset 0x049E5680
		Ram Offset 0x1849e6280
		Virtual Method Slot: 65535

	Method: DeserializeLoadFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E8890
		Ram Offset 0x1849e9490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: deserializationJobData
			Type: ProjectM.DeserializationJobData
			Default Value: 
	Method: RemapEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049EC850
		Ram Offset 0x1849ed450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deserializationJobData
			Type: ProjectM.DeserializationJobData
			Default Value: 
		Parameter 1:
			Name: fromOldToNew
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: fromNewToOld
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: oldExistingVersionsByEntityIndex
			Type: Unity.Collections.NativeArray`1<System.Int32>
			Default Value: 
	Method: PrintRemappingFailures:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049EB5B0
		Ram Offset 0x1849ec1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: failedEntityRemappings
			Type: Unity.Collections.NativeList`1<ProjectM.SLSEntityRemapping/FailedRemapping>
			Default Value: 
		Parameter 1:
			Name: fromNewToOld
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: oldExistingVersionsByEntityIndex
			Type: Unity.Collections.NativeArray`1<System.Int32>
			Default Value: 
	Method: SetupOldToNewEntityRemappingHashMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049ED030
		Ram Offset 0x1849edc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deserializationJobData
			Type: ProjectM.DeserializationJobData
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 2:
			Name: fromOldToNew
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: fromNewToOld
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
	Method: CopyDataFromPrefabs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E60E0
		Ram Offset 0x1849e6ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.DeserializationJobData
			Default Value: 
	Method: Debug_ValidateAllEntityDataCopied:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E71B0
		Ram Offset 0x1849e7db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.DeserializationJobData
			Default Value: 
		Parameter 1:
			Name: nonRemappedEntitiesHashSet
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
	Method: CopyDataFromPrefabEntityToEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E5930
		Ram Offset 0x1849e6530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: headerData
			Type: ProjectM.DeserializationJobData/HeaderData
			Default Value: 
		Parameter 2:
			Name: deserializedArchetype
			Type: ProjectM.DeserializationJobData/DeserializedArchetype
			Default Value: 
		Parameter 3:
			Name: srcEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: dstEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 6:
			Name: prefabRemapping
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
	Method: DeserializeWorldData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E9FD0
		Ram Offset 0x1849eabd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadPathDirectory
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: existingVersionsByEntityIndex
			Type: Unity.Collections.NativeArray`1<System.Int32>
			Default Value: 
	Method: DeserializeSystemData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049E9760
		Ram Offset 0x1849ea360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadPathDirectory
			Type: System.String
			Default Value: 
	Method: DebugAndValidateData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deserializationJobData
			Type: ProjectM.DeserializationJobData
			Default Value: 
	Method: RemapAIBlackboards:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049EBD30
		Ram Offset 0x1849ec930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromOldToNewEntity
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: oldExistingVersionsByEntityIndex
			Type: Unity.Collections.NativeArray`1<System.Int32>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049EDFE0
		Ram Offset 0x1849eebe0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049EA220
		Ram Offset 0x1849eae20
		Virtual Method Slot: 4
