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
		File Offset 0x02614B10
		Ram Offset 0x182615d10
		Virtual Method Slot: 14

	Method: Allowed:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 17

	Method: GetLocalAppDataPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02614700
		Ram Offset 0x182615900
		Virtual Method Slot: 65535

	Method: OpenLogsFolder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02616BB0
		Ram Offset 0x182617db0
		Virtual Method Slot: 65535

	Method: OpenLogsFolder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02616A60
		Ram Offset 0x182617c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileToSelect
			Type: System.String
			Default Value: 
	Method: OpenCrashDumpFolder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02616900
		Ram Offset 0x182617b00
		Virtual Method Slot: 65535

	Method: OpenEditorLogsFolder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026169B0
		Ram Offset 0x182617bb0
		Virtual Method Slot: 65535

	Method: DoConnect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0260B7C0
		Ram Offset 0x18260c9c0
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
		File Offset 0x0260B570
		Ram Offset 0x18260c770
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
		File Offset 0x02617720
		Ram Offset 0x182618920
		Virtual Method Slot: 65535

	Method: JobThreads:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02614710
		Ram Offset 0x182615910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: threads
			Type: System.Int32
			Default Value: 
	Method: DumpArchetypeInformationCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0260BD80
		Ram Offset 0x18260cf80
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
		File Offset 0x02610830
		Ram Offset 0x182611a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpDynamicBufferMemoryFootprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02610980
		Ram Offset 0x182611b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: DumpBlobAssetMemoryFootprintsCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0260D120
		Ram Offset 0x18260e320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpBlobAssetMemoryFootprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0260D270
		Ram Offset 0x18260e470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: RecursiveFindBlobAssetReferences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026178D0
		Ram Offset 0x182618ad0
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
		File Offset 0x0260F2F0
		Ram Offset 0x1826104f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpComponentMemoryFootprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0260F440
		Ram Offset 0x182610640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: DumpChunkFragmentationCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0260F180
		Ram Offset 0x182610380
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
		File Offset 0x02616C00
		Ram Offset 0x182617e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: PrintDestroyEventsCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026174B0
		Ram Offset 0x1826186b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: LogDestroyEventsCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026147F0
		Ram Offset 0x1826159f0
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
		File Offset 0x02617C10
		Ram Offset 0x182618e10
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
		File Offset 0x02614B00
		Ram Offset 0x182615d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: UnloadUnusedAssets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02618A10
		Ram Offset 0x182619c10
		Virtual Method Slot: 65535

	Method: GCCollect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02614500
		Ram Offset 0x182615700
		Virtual Method Slot: 65535

	Method: SetSystemEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02617DF0
		Ram Offset 0x182618ff0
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
		File Offset 0x02614550
		Ram Offset 0x182615750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpEverything:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026131D0
		Ram Offset 0x1826143d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpSystemMemory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02613F80
		Ram Offset 0x182615180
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
		File Offset 0x02611D60
		Ram Offset 0x182612f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: which
			Type: System.String
			Default Value: 
	Method: DumpEntityQueries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02611660
		Ram Offset 0x182612860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: DumpQueryArchetypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02613660
		Ram Offset 0x182614860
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
		File Offset 0x0260C060
		Ram Offset 0x18260d260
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
		File Offset 0x0260FF80
		Ram Offset 0x182611180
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
		File Offset 0x0260E410
		Ram Offset 0x18260f610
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
		File Offset 0x02613180
		Ram Offset 0x182614380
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
		File Offset 0x02618030
		Ram Offset 0x182619230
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
		File Offset 0x026184C0
		Ram Offset 0x1826196c0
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
		File Offset 0x026133E0
		Ram Offset 0x1826145e0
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
		File Offset 0x02611EB0
		Ram Offset 0x1826130b0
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
		File Offset 0x02616DE0
		Ram Offset 0x182617fe0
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
		File Offset 0x05226940
		Ram Offset 0x185227b40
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
		File Offset 0x02614220
		Ram Offset 0x182615420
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
		File Offset 0x01E29050
		Ram Offset 0x181e2a250
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02618A20
		Ram Offset 0x182619c20
		Virtual Method Slot: 65535

	Method: <DumpBlobAssetMemoryFootprints>g__GetReadableTypeName|19_0:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x026185D0
		Ram Offset 0x1826197d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeToFixNameFor
			Type: System.Type
			Default Value: 
	Method: <DumpQueryArchetypes>g__AppendData|41_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x026187D0
		Ram Offset 0x1826199d0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 4
