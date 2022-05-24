Type: ProjectM.InitializeNewSpawnChainSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.InitializeNewSpawnChainSystem/<>c__DisplayClass6_0
		ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RequiredPrefabs
		Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>InitializeNewSpawnChains_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>InitializeNewSpawnChains_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02962F20
		Ram Offset 0x182964120
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02962FF0
		Ram Offset 0x1829641f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02963050
		Ram Offset 0x182964250
		Virtual Method Slot: 13

	Method: InitializeNewSpawnChains:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02962A80
		Ram Offset 0x182963c80
		Virtual Method Slot: 65535

	Method: ConvertOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02962E10
		Ram Offset 0x182964010
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForInitializeNewSpawnChains_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02963060
		Ram Offset 0x182964260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_InitializeNewSpawnChains_RunWithoutJobSystem_0000181A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02962DC0
		Ram Offset 0x182963fc0
		Virtual Method Slot: 65535
