Type: ProjectM.SetMapMarkerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SetMapMarkerSystem/<>c__DisplayClass4_0
		ProjectM.SetMapMarkerSystem/<>c__DisplayClass6_0
		ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.SetMapMarkerSystem/ProjectM.<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerBootstrapSystem
		Type: ProjectM.ServerBootstrapSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>TryFindUserCustomMapIcon_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>TryFindUserCustomMapIcon_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0249E860
		Ram Offset 0x18249fa60
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0249EA00
		Ram Offset 0x18249fc00
		Virtual Method Slot: 13

	Method: TryFindOrSpawnCustomMapIcon:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0249EB90
		Ram Offset 0x18249fd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: iconEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryFindUserCustomMapIcon:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0249ECE0
		Ram Offset 0x18249fee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: iconEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0249E480
		Ram Offset 0x18249f680
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0249EE90
		Ram Offset 0x1824a0090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryFindUserCustomMapIcon_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0249F020
		Ram Offset 0x1824a0220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0_RunWithoutJobSystem_000005EF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0249E430
		Ram Offset 0x18249f630
		Virtual Method Slot: 65535
