Type: ProjectM.Network.StoreDestroyedEntitiesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.StoreDestroyedEntitiesSystem/<>c__DisplayClass10_0
		ProjectM.Network.StoreDestroyedEntitiesSystem/ProjectM.Network.<>c__DisplayClass_CreateDestroyedEntities

	Field: _DestroyedEntityPrefabs
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkSnapshotType,Unity.Entities.Entity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrevNewDestroyedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DestroyQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _UserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _LastUpdateFrame
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>CreateDestroyedEntities_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>CreateDestroyedEntities_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: CreateDestroyPrefab:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x03727D90
		Ram Offset 0x183728990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00443130
		Ram Offset 0x180443d30
		Virtual Method Slot: 5

	Method: CreateDestroyPrefabs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0043DC70
		Ram Offset 0x18043e870
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00443360
		Ram Offset 0x180443f60
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00443450
		Ram Offset 0x180444050
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004439B0
		Ram Offset 0x1804445b0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00443010
		Ram Offset 0x180443c10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateDestroyedEntities_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x004437B0
		Ram Offset 0x1804443b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateDestroyedEntities_RunWithoutJobSystem_000005C5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00442FC0
		Ram Offset 0x180443bc0
		Virtual Method Slot: 65535
