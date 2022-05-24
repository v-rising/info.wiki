Type: ProjectM.SetCurrentMapZoneSystem_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SetCurrentMapZoneSystem_Server/InstantiateWorldZone
		ProjectM.SetCurrentMapZoneSystem_Server/<>c__DisplayClass5_0
		ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WorldZoneCollectionQueries
		Type: ProjectM.WorldZoneCollectionQueries
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048D4FE0
		Ram Offset 0x1848d5be0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048D4840
		Ram Offset 0x1848d5440
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048D5070
		Ram Offset 0x1848d5c70
		Virtual Method Slot: 13

	Method: InstantiateMapEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4CB0
		Ram Offset 0x1848d58b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: mapZoneDataPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: zoneId
			Type: ProjectM.Terrain.WorldZoneId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x048D4ED0
		Ram Offset 0x1848d5ad0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x048D5460
		Ram Offset 0x1848d6060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001344$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4C60
		Ram Offset 0x1848d5860
		Virtual Method Slot: 65535
