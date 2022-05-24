Type: ProjectM.SpawnRegionSpawnSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SpawnRegionSpawnSystem/SpawnEvent
		ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DestroyQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>SpawnSpawnRegionEntities_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>SpawnSpawnRegionEntities_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E8A30
		Ram Offset 0x1847e9630
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E8A90
		Ram Offset 0x1847e9690
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__4_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047E8BA0
		Ram Offset 0x1847e97a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnEvent
			Type: ProjectM.SpawnRegionSpawnSystem/SpawnEvent
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047E8890
		Ram Offset 0x1847e9490
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawnSpawnRegionEntities_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047E9290
		Ram Offset 0x1847e9e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 