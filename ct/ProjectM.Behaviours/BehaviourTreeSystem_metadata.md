Type: ProjectM.Behaviours.BehaviourTreeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Behaviours.BehaviourTreeSystem/BehaviourTreeJob
		ProjectM.Behaviours.BehaviourTreeSystem/<>c__DisplayClass20_0
		ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Behaviours.BehaviourTreeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CollisionDetectionSystem
		Type: ProjectM.CollisionDetectionSystem_Server
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _AiPrioritizationSystem
		Type: ProjectM.AiPrioritizationSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _FactionLookupSystem
		Type: ProjectM.FactionLookupSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _CleanupDeadBehaviourTreeQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CastleWorkstationQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _AiDamageTakenEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _TransitionEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _AiDebugEnabled
		Type: SingletonAccessor`1<ProjectM.AiDebugEnabled>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _Randoms
		Type: Unity.Collections.NativeArray`1<Unity.Mathematics.Random>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_9
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0282F170
		Ram Offset 0x182830370
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0282F6C0
		Ram Offset 0x1828308c0
		Virtual Method Slot: 9

	Method: GetTimeOfDay:
		Accessibility: Private
		Return Type: ProjectM.TimeOfDay
		File Offset 0x0282EB40
		Ram Offset 0x18282fd40
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0282F780
		Ram Offset 0x182830980
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0282ECE0
		Ram Offset 0x18282fee0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02831690
		Ram Offset 0x182832890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028317F0
		Ram Offset 0x1828329f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000055E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0282EC40
		Ram Offset 0x18282fe40
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000567$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0282EC90
		Ram Offset 0x18282fe90
		Virtual Method Slot: 65535
