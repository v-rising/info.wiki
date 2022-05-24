Type: ProjectM.RagdollDriverSystem_Destroy:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.RagdollDriverSystem_Destroy/<>c__DisplayClass2_0
		ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_CleanupOrphans
		ProjectM.RagdollDriverSystem_Destroy/ProjectM.<>c__DisplayClass_Timeout

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>CleanupOrphans_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>CleanupOrphans_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>Timeout_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Timeout_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0248B390
		Ram Offset 0x18248c590
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0248B3F0
		Ram Offset 0x18248c5f0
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
		File Offset 0x0248AFC0
		Ram Offset 0x18248c1c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanupOrphans_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0248B730
		Ram Offset 0x18248c930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTimeout_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0248B890
		Ram Offset 0x18248ca90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Timeout_RunWithoutJobSystem_00000CB6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0248AF70
		Ram Offset 0x18248c170
		Virtual Method Slot: 65535
