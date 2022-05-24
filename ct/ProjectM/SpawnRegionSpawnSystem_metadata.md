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
		File Offset 0x01E2E650
		Ram Offset 0x181e2f850
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E2E6B0
		Ram Offset 0x181e2f8b0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__4_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E2E7C0
		Ram Offset 0x181e2f9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnEvent
			Type: ProjectM.SpawnRegionSpawnSystem/SpawnEvent
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E2E4B0
		Ram Offset 0x181e2f6b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawnSpawnRegionEntities_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E2EEB0
		Ram Offset 0x181e300b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 