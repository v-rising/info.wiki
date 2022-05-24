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
		File Offset 0x04AD3720
		Ram Offset 0x184ad4320
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AD37F0
		Ram Offset 0x184ad43f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AD3850
		Ram Offset 0x184ad4450
		Virtual Method Slot: 13

	Method: InitializeNewSpawnChains:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04AD3280
		Ram Offset 0x184ad3e80
		Virtual Method Slot: 65535

	Method: ConvertOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04AD3610
		Ram Offset 0x184ad4210
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForInitializeNewSpawnChains_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04AD3860
		Ram Offset 0x184ad4460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_InitializeNewSpawnChains_RunWithoutJobSystem_0000181A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD35C0
		Ram Offset 0x184ad41c0
		Virtual Method Slot: 65535
