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
		File Offset 0x0244A1C0
		Ram Offset 0x18244b3c0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0244A3B0
		Ram Offset 0x18244b5b0
		Virtual Method Slot: 13

	Method: ConvertReferredPrefabsOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02445770
		Ram Offset 0x182446970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: header
			Type: ProjectM.DeserializationJobData/HeaderData
			Default Value: 
	Method: ResetLoadedPersistenceForTest:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0244CB30
		Ram Offset 0x18244dd30
		Virtual Method Slot: 65535

	Method: SetLoadState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0244CD50
		Ram Offset 0x18244df50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadState
			Type: ProjectM.ServerStartupState/State
			Default Value: 
	Method: TryReadHeaderMetadata:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0244DC90
		Ram Offset 0x18244ee90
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
		File Offset 0x02447750
		Ram Offset 0x182448950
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
		File Offset 0x02445510
		Ram Offset 0x182446710
		Virtual Method Slot: 65535

	Method: DeserializeLoadFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02448720
		Ram Offset 0x182449920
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
		File Offset 0x0244C6E0
		Ram Offset 0x18244d8e0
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
		File Offset 0x0244B440
		Ram Offset 0x18244c640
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
		File Offset 0x0244CEC0
		Ram Offset 0x18244e0c0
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
		File Offset 0x02445F70
		Ram Offset 0x182447170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.DeserializationJobData
			Default Value: 
	Method: Debug_ValidateAllEntityDataCopied:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02447040
		Ram Offset 0x182448240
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
		File Offset 0x024457C0
		Ram Offset 0x1824469c0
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
		File Offset 0x02449E60
		Ram Offset 0x18244b060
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
		File Offset 0x024495F0
		Ram Offset 0x18244a7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadPathDirectory
			Type: System.String
			Default Value: 
	Method: DebugAndValidateData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deserializationJobData
			Type: ProjectM.DeserializationJobData
			Default Value: 
	Method: RemapAIBlackboards:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0244BBC0
		Ram Offset 0x18244cdc0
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
		File Offset 0x0244DE70
		Ram Offset 0x18244f070
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0244A0B0
		Ram Offset 0x18244b2b0
		Virtual Method Slot: 4
