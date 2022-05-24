Type: ProjectM.DefaultWorldConsoleCommandSystem:
	Base Class: 
		ProjectM.ConsoleCommandSystem

	Interfaces:

	Nested Types:
		ProjectM.DefaultWorldConsoleCommandSystem/BlobField
		ProjectM.DefaultWorldConsoleCommandSystem/ComponentDump
		ProjectM.DefaultWorldConsoleCommandSystem/SystemEntityQuery
		ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData
		ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo
		ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData
		ProjectM.DefaultWorldConsoleCommandSystem/BlobMemoryData
		ProjectM.DefaultWorldConsoleCommandSystem/ArchetypeInfo
		ProjectM.DefaultWorldConsoleCommandSystem/ChunkContentCount
		ProjectM.DefaultWorldConsoleCommandSystem/PrefabDumpCategory
		ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDKey
		ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry
		ProjectM.DefaultWorldConsoleCommandSystem/<>c__DisplayClass4_0
		ProjectM.DefaultWorldConsoleCommandSystem/<>c
		ProjectM.DefaultWorldConsoleCommandSystem/<>c__DisplayClass55_0

	Static Field: LogsFolderPath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: EditorLogsFolderPath
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: CrashDumpFolderPath
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ClientWorldManager
		Type: ProjectM.ClientWorldManager
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreateConsoleCommands:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00DDA970
		Ram Offset 0x180ddb570
		Virtual Method Slot: 14

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 17

	Method: GetLocalAppDataPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DDA560
		Ram Offset 0x180ddb160
		Virtual Method Slot: 65535

	Method: OpenLogsFolder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DDCA10
		Ram Offset 0x180ddd610
		Virtual Method Slot: 65535

	Method: OpenLogsFolder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DDC8C0
		Ram Offset 0x180ddd4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileToSelect
			Type: System.String
			Default Value: 
	Method: OpenCrashDumpFolder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DDC760
		Ram Offset 0x180ddd360
		Virtual Method Slot: 65535

	Method: OpenEditorLogsFolder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DDC810
		Ram Offset 0x180ddd410
		Virtual Method Slot: 65535

	Method: DoConnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD1620
		Ram Offset 0x180dd2220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: address
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: password
			Type: System.String
			Default Value: 
	Method: DoConnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD13D0
		Ram Offset 0x180dd1fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectAddress
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
		Parameter 1:
			Name: password
			Type: System.String
			Default Value: 
	Method: Reconnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDD580
		Ram Offset 0x180dde180
		Virtual Method Slot: 65535

	Method: JobThreads:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDA570
		Ram Offset 0x180ddb170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: threads
			Type: System.Int32
			Default Value: 
	Method: DumpArchetypeInformationCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD1BE0
		Ram Offset 0x180dd27e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: numToPrint
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: fullInfo
			Type: System.Boolean
			Default Value: 
	Method: DumpDynamicBufferMemoryFootprintsCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD6690
		Ram Offset 0x180dd7290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpDynamicBufferMemoryFootprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD67E0
		Ram Offset 0x180dd73e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: DumpBlobAssetMemoryFootprintsCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD2F80
		Ram Offset 0x180dd3b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpBlobAssetMemoryFootprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD30D0
		Ram Offset 0x180dd3cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: RecursiveFindBlobAssetReferences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDD730
		Ram Offset 0x180dde330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: offsetFromBase
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: blobFields
			Type: System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/BlobField>
			Default Value: 
		Parameter 3:
			Name: alreadyVisitedTypes
			Type: System.Collections.Generic.HashSet`1<System.Type>
			Default Value: 
	Method: DumpComponentMemoryFootprintsCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD5150
		Ram Offset 0x180dd5d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpComponentMemoryFootprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD52A0
		Ram Offset 0x180dd5ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: DumpChunkFragmentationCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD4FE0
		Ram Offset 0x180dd5be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: extraDebugging
			Type: System.Boolean
			Default Value: 
	Method: PerformChunkDefragmentationCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDCA60
		Ram Offset 0x180ddd660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: PrintDestroyEventsCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDD310
		Ram Offset 0x180dddf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: LogDestroyEventsCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDA650
		Ram Offset 0x180ddb250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: SetOptimizedQueryStateCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDDA70
		Ram Offset 0x180dde670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: MeasureSystemPerformance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDA960
		Ram Offset 0x180ddb560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: UnloadUnusedAssets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDE870
		Ram Offset 0x180ddf470
		Virtual Method Slot: 65535

	Method: GCCollect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDA360
		Ram Offset 0x180ddaf60
		Virtual Method Slot: 65535

	Method: SetSystemEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDDC50
		Ram Offset 0x180dde850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: system
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: GarbageCollectArchetypesCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDA3B0
		Ram Offset 0x180ddafb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpEverything:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD9030
		Ram Offset 0x180dd9c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpSystemMemory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD9DE0
		Ram Offset 0x180dda9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: alsoLogToConsole
			Type: System.Boolean
			Default Value: 
	Method: DumpEntityQueries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD7BC0
		Ram Offset 0x180dd87c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpEntityQueries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD74C0
		Ram Offset 0x180dd80c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: DumpQueryArchetypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD94C0
		Ram Offset 0x180dda0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onlyRequired
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: alsoLogToConsole
			Type: System.Boolean
			Default Value: 
	Method: DumpArchetypeInformation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD1EC0
		Ram Offset 0x180dd2ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: serverOrClient
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: numToPrint
			Type: System.Int32
			Default Value: 0
		Parameter 4:
			Name: fullInfo
			Type: System.Boolean
			Default Value: False
	Method: DumpComponentTypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD5DE0
		Ram Offset 0x180dd69e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: description
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: numToPrint
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: fullInfo
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 4:
			Name: componentTypeDictionary
			Type: System.Collections.Generic.Dictionary`2<Unity.Entities.ComponentType, System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/TypeWithInfo>>>
			Default Value: 
	Method: DumpChunkAnalysis:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD4270
		Ram Offset 0x180dd4e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 
	Method: DumpEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD8FE0
		Ram Offset 0x180dd9be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: entityStr
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: fullDump
			Type: System.Boolean
			Default Value: 
	Method: TryParseEntityAndWorld:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00DDDE90
		Ram Offset 0x180ddea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: entityStr
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 3:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryParseEntity:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00DDE320
		Ram Offset 0x180ddef20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DumpPrefabGUIDEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD9240
		Ram Offset 0x180dd9e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: componentStr
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: includeDisabled
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: includePrefabs
			Type: System.Boolean
			Default Value: 
	Method: DumpEntitySummaryForWorld:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DD7D10
		Ram Offset 0x180dd8910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: includeDisabled
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: includePrefabs
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: PrintData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDCC40
		Ram Offset 0x180ddd840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 2:
			Name: category
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: sortedList
			Type: System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/PrefabGUIDEntry>
			Default Value: 
	Method: ListToStringWithColumns:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01C52860
		Ram Offset 0x181c53460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
		Parameter 1:
			Name: columnSeparator
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: columnToString
			Type: System.Func`2<T, System.String>[]
			Default Value: 
	Method: FindCategory:
		Accessibility: Private
		Return Type: ProjectM.DefaultWorldConsoleCommandSystem/PrefabDumpCategory
		File Offset 0x00DDA080
		Ram Offset 0x180ddac80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DC6FA0
		Ram Offset 0x180dc7ba0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DDE880
		Ram Offset 0x180ddf480
		Virtual Method Slot: 65535

	Method: <DumpBlobAssetMemoryFootprints>g__GetReadableTypeName|19_0:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x00DDE430
		Ram Offset 0x180ddf030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeToFixNameFor
			Type: System.Type
			Default Value: 
	Method: <DumpQueryArchetypes>g__AppendData|41_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00DDE630
		Ram Offset 0x180ddf230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemDatas
			Type: System.Collections.Generic.List`1<ProjectM.DefaultWorldConsoleCommandSystem/QueryArchetypeData>
			Default Value: 
		Parameter 1:
			Name: builder
			Type: System.Text.StringBuilder
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 4
