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
		File Offset 0x04788730
		Ram Offset 0x184789330
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04788800
		Ram Offset 0x184789400
		Virtual Method Slot: 13

	Method: SpawnUnit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04788950
		Ram Offset 0x184789550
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047886C0
		Ram Offset 0x1847892c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04788F10
		Ram Offset 0x184789b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 