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
		File Offset 0x047E6FA0
		Ram Offset 0x1847e7ba0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E7070
		Ram Offset 0x1847e7c70
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E70B0
		Ram Offset 0x1847e7cb0
		Virtual Method Slot: 13

	Method: SpawnPhysicsObjectsOnDeath:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047E70C0
		Ram Offset 0x1847e7cc0
		Virtual Method Slot: 65535

	Method: ConvertOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047E6D00
		Ram Offset 0x1847e7900
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawnPhysicsObjectsOnDeath_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047E7390
		Ram Offset 0x1847e7f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0_RunWithoutJobSystem_000010A0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E6CB0
		Ram Offset 0x1847e78b0
		Virtual Method Slot: 65535
