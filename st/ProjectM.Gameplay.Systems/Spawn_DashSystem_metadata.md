Type: ProjectM.Gameplay.Spawn_DashSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Spawn_DashSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _SpawnDashQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B80C70
		Ram Offset 0x180b81870
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__1_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8920
		Ram Offset 0x1800c9520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dash
			Type: ProjectM.Dash
			Default Value: 
		Parameter 1:
			Name: lifeTime
			Type: ProjectM.LifeTime
			Default Value: 
		Parameter 2:
			Name: spawnDash
			Type: ProjectM.DashSpawn
			Default Value: 
		Parameter 3:
			Name: buff
			Type: ProjectM.Buff
			Default Value: 
		Parameter 4:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 5:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00B80B60
		Ram Offset 0x180b81760
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B80DA0
		Ram Offset 0x180b819a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000F9B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B80B10
		Ram Offset 0x180b81710
		Virtual Method Slot: 65535
