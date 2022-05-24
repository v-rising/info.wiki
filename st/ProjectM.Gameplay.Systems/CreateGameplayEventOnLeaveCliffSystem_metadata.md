Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/<>c__DisplayClass4_0
		ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: THRESHOLD
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1.5

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E5820
		Ram Offset 0x1810e6420
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E58C0
		Ram Offset 0x1810e64c0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x010E5710
		Ram Offset 0x1810e6310
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010E5B10
		Ram Offset 0x1810e6710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000011F0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E56C0
		Ram Offset 0x1810e62c0
		Virtual Method Slot: 65535
