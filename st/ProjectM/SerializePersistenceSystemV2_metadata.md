Type: ProjectM.SerializePersistenceSystemV2:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SerializePersistenceSystemV2/ArchetypeWithChunkCount
		ProjectM.SerializePersistenceSystemV2/SerializeJobData
		ProjectM.SerializePersistenceSystemV2/SerializedComponentType
		ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize
		ProjectM.SerializePersistenceSystemV2/SerializePersistentChunksJob
		ProjectM.SerializePersistenceSystemV2/SerializeWorldDataJob
		ProjectM.SerializePersistenceSystemV2/SerializeSharedComponentsJob
		ProjectM.SerializePersistenceSystemV2/WriteToDiskJob
		ProjectM.SerializePersistenceSystemV2/FinalizeWritersJob
		ProjectM.SerializePersistenceSystemV2/LogErrorsJob
		ProjectM.SerializePersistenceSystemV2/ArchetypeDebugData
		ProjectM.SerializePersistenceSystemV2/DebugSerializedComponentSize
		ProjectM.SerializePersistenceSystemV2/<>c
		ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass38_0
		ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass39_0
		ProjectM.SerializePersistenceSystemV2/<>c__DisplayClass57_0
		ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_SerializeHeader
		ProjectM.SerializePersistenceSystemV2/ProjectM.<>c__DisplayClass_PrepareArchetypeJobData

	Static Field: CHUNKSERIALIZE_JOB_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: WRITER_JOB_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: SERIALIZE_JOB_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PersistenceDebuggingSingleton
		Type: SingletonAccessor`1<ProjectM.PersistenceDebuggingEnabled>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ECBSyncPointManager
		Type: ProjectM.ECBSyncPointManager
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _NewPrefabsRegisteredQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PersistenceQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ExcludePersistenceQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ExcludeComponentTypes
		Type: Unity.Collections.NativeBitArray
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ComponentsThatExcludeArchetypes
		Type: Unity.Collections.NativeBitArray
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _ArchetypesWithChunkCount
		Type: Unity.Collections.NativeList`1<ProjectM.SerializePersistenceSystemV2/ArchetypeWithChunkCount>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _ArchetypeChunks
		Type: Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _TypesToLogErrorFor
		Type: Unity.Collections.NativeBitArray
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _RemoveFromArchetype
		Type: Unity.Collections.NativeBitArray
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _DebugSerializedComponentSizes
		Type: Unity.Collections.NativeArray`1<System.Int64>[]
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _DebugSerializedBitsPerArchetype
		Type: Unity.Collections.NativeList`1<System.Int64>[]
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _NetBuffers
		Type: ProjectM.DynamicNetBufferData[]
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _SharedComponentsToSerialize
		Type: Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize>[]
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _WorldNetBuffer
		Type: ProjectM.DynamicNetBufferData
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _SystemDataNetBuffer
		Type: ProjectM.DynamicNetBufferData
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _TypesWithErrors
		Type: Unity.Collections.NativeList`1<System.Int32>[]
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _JobDatas
		Type: Unity.Collections.NativeArray`1<ProjectM.SerializePersistenceSystemV2/SerializeJobData>
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _TotalChunksToSerialize
		Type: Unity.Collections.NativeReference`1<System.Int32>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _SuccessfulWritersArray
		Type: Unity.Collections.NativeArray`1<System.Boolean>
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _WriteToDiskDependency
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _TempHeaderPath
		Type: System.String
		Offset in Defining Type: 0x178
		Has Default: False

	Field: _HeaderSuccess
		Type: System.Boolean
		Offset in Defining Type: 0x180
		Has Default: False

	Field: _HeaderIsDirty
		Type: System.Boolean
		Offset in Defining Type: 0x181
		Has Default: False

	Field: <>SerializeHeader_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x188
		Has Default: False

	Field: <>PrepareArchetypeJobData_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x190
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_28
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x198
		Has Default: False

	Field: _SingletonEntityQuery_SavePersistentDataEvent_29
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1A8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F66D0
		Ram Offset 0x1847f72d0
		Virtual Method Slot: 5

	Method: Initialize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047F5C50
		Ram Offset 0x1847f6850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveConfig
			Type: ProjectM.ServerRuntimeSettings
			Default Value: 
	Method: SetupQueries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047FD140
		Ram Offset 0x1847fdd40
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F67F0
		Ram Offset 0x1847f73f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F6BF0
		Ram Offset 0x1847f77f0
		Virtual Method Slot: 13

	Method: TriggerSave:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047FD630
		Ram Offset 0x1847fe230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveEvent
			Type: ProjectM.SavePersistentDataEvent
			Default Value: 
		Parameter 1:
			Name: saveConfig
			Type: ProjectM.ServerRuntimeSettings
			Default Value: 
	Method: SerializeHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047FC2E0
		Ram Offset 0x1847fcee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveConfig
			Type: ProjectM.ServerRuntimeSettings
			Default Value: 
	Method: PrepareArchetypeJobData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047F7030
		Ram Offset 0x1847f7c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: query
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: SerializeSystemData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047FCB70
		Ram Offset 0x1847fd770
		Virtual Method Slot: 65535

	Method: ScheduleSerializationJobs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047FB280
		Ram Offset 0x1847fbe80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: excludeComponentTypes
			Type: Unity.Collections.NativeBitArray
			Default Value: 
	Method: GetFreeTempDirectoryPath:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x047F5B50
		Ram Offset 0x1847f6750
		Virtual Method Slot: 65535

	Method: ScheduleWriteToDiskJob:
		Accessibility: Private
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x047FC0B0
		Ram Offset 0x1847fccb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: netBufferData
			Type: ProjectM.DynamicNetBufferData
			Default Value: 
		Parameter 3:
			Name: expectMoreThanZeroBytes
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: successfulWriterArray
			Type: Unity.Collections.NativeArray`1<System.Boolean>
			Default Value: 
		Parameter 5:
			Name: writerJobIndex
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: ManualSave:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047F6330
		Ram Offset 0x1847f6f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: synchronousSave
			Type: System.Boolean
			Default Value: 
	Method: MoveDirectory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047F63A0
		Ram Offset 0x1847f6fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourcePath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: targetPath
			Type: System.String
			Default Value: 
	Method: DeleteDirectory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047F5AE0
		Ram Offset 0x1847f66e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: PrintSerializationDebugData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047F72C0
		Ram Offset 0x1847f7ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveDirectoryPath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: excludeComponentTypes
			Type: Unity.Collections.NativeBitArray
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047FDEB0
		Ram Offset 0x1847feab0
		Virtual Method Slot: 65535

	Method: <PrintSerializationDebugData>g__LogOrDump|57_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x047FDE10
		Ram Offset 0x1847fea10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dumpFileBuilder
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: logText
			Type: System.String
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047F6470
		Ram Offset 0x1847f7070
		Virtual Method Slot: 4

	Method: Initialize$<>c__DisplayClass_PrepareArchetypeJobData_RunWithoutJobSystem_000015EE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047F5C00
		Ram Offset 0x1847f6800
		Virtual Method Slot: 65535
