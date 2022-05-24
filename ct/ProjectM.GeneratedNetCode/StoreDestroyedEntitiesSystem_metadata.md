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
		File Offset 0x04C42610
		Ram Offset 0x184c43810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01EE2D30
		Ram Offset 0x181ee3f30
		Virtual Method Slot: 5

	Method: CreateDestroyPrefabs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01EDD870
		Ram Offset 0x181edea70
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01EE2F60
		Ram Offset 0x181ee4160
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01EE3050
		Ram Offset 0x181ee4250
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01EE35B0
		Ram Offset 0x181ee47b0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01EE2C10
		Ram Offset 0x181ee3e10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateDestroyedEntities_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01EE33B0
		Ram Offset 0x181ee45b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateDestroyedEntities_RunWithoutJobSystem_000005B4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01EE2BC0
		Ram Offset 0x181ee3dc0
		Virtual Method Slot: 65535
