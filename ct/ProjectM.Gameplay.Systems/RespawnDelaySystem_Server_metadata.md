Type: ProjectM.Gameplay.Systems.RespawnDelaySystem_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/<>c__DisplayClass5_0
		ProjectM.Gameplay.Systems.RespawnDelaySystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrierSystem
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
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

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02494A20
		Ram Offset 0x182495c20
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02494B30
		Ram Offset 0x182495d30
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
		File Offset 0x02494910
		Ram Offset 0x182495b10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02494E70
		Ram Offset 0x182496070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000015F7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024948C0
		Ram Offset 0x182495ac0
		Virtual Method Slot: 65535
