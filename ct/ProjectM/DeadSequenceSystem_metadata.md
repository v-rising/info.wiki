Type: ProjectM.DeadSequenceSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DeadSequenceSystem/<>c__DisplayClass4_0
		ProjectM.DeadSequenceSystem/<>c__DisplayClass4_1
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AE5DB0
		Ram Offset 0x182ae6fb0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AE5E40
		Ram Offset 0x182ae7040
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AE5E80
		Ram Offset 0x182ae7080
		Virtual Method Slot: 13

	Method: DestroyDeathSequences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE5810
		Ram Offset 0x182ae6a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deadSequence
			Type: ProjectM.DeadSequence
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02AE5990
		Ram Offset 0x182ae6b90
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02AE65C0
		Ram Offset 0x182ae77c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02AE67C0
		Ram Offset 0x182ae79c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02AE69C0
		Ram Offset 0x182ae7bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000089E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE58A0
		Ram Offset 0x182ae6aa0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000008A7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE58F0
		Ram Offset 0x182ae6af0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_000008B0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE5940
		Ram Offset 0x182ae6b40
		Virtual Method Slot: 65535
