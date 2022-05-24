Type: ProjectM.UnitSpawnerUpdateSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UnitSpawnerUpdateSystem/<>c__DisplayClass4_0
		ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DC4530
		Ram Offset 0x181dc5730
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DC4600
		Ram Offset 0x181dc5800
		Virtual Method Slot: 13

	Method: SpawnUnit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DC4750
		Ram Offset 0x181dc5950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stationEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: spawnBasePosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: minRange
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: maxRange
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: lifeTime
			Type: System.Single
			Default Value: -1
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01DC44C0
		Ram Offset 0x181dc56c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DC4D10
		Ram Offset 0x181dc5f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 