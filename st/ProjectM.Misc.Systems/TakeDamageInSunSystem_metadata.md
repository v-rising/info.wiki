Type: ProjectM.TakeDamageInSunSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0
		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _HealthChangeBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ServerBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _SingletonEntityQuery_Sun_9
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011AEDE0
		Ram Offset 0x1811af9e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011AEF80
		Ram Offset 0x1811afb80
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011AEFC0
		Ram Offset 0x1811afbc0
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
		File Offset 0x011AEBD0
		Ram Offset 0x1811af7d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011AF880
		Ram Offset 0x1811b0480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011AFA80
		Ram Offset 0x1811b0680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011AFC80
		Ram Offset 0x1811b0880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000013A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011AEB80
		Ram Offset 0x1811af780
		Virtual Method Slot: 65535
