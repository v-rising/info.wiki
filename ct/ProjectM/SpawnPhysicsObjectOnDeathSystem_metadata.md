Type: ProjectM.SpawnPhysicsObjectOnDeathSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SpawnPhysicsObjectOnDeathSystem/<>c__DisplayClass7_0
		ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RequiredPrefabs
		Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>SpawnPhysicsObjectsOnDeath_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>SpawnPhysicsObjectsOnDeath_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E2CBC0
		Ram Offset 0x181e2ddc0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E2CC90
		Ram Offset 0x181e2de90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E2CCD0
		Ram Offset 0x181e2ded0
		Virtual Method Slot: 13

	Method: SpawnPhysicsObjectsOnDeath:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E2CCE0
		Ram Offset 0x181e2dee0
		Virtual Method Slot: 65535

	Method: ConvertOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E2C920
		Ram Offset 0x181e2db20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawnPhysicsObjectsOnDeath_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E2CFB0
		Ram Offset 0x181e2e1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0_RunWithoutJobSystem_000010A0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E2C8D0
		Ram Offset 0x181e2dad0
		Virtual Method Slot: 65535
