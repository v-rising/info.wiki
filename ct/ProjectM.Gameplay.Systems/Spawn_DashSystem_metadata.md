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
		File Offset 0x02295540
		Ram Offset 0x182296740
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__1_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014D1EB0
		Ram Offset 0x1814d30b0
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
		File Offset 0x02295430
		Ram Offset 0x182296630
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02295670
		Ram Offset 0x182296870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000F9B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022953E0
		Ram Offset 0x1822965e0
		Virtual Method Slot: 65535
