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
		File Offset 0x00D03990
		Ram Offset 0x180d04590
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D039F0
		Ram Offset 0x180d045f0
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
		File Offset 0x00D035C0
		Ram Offset 0x180d041c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanupOrphans_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D03D30
		Ram Offset 0x180d04930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTimeout_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D03E90
		Ram Offset 0x180d04a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Timeout_RunWithoutJobSystem_00000CB6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D03570
		Ram Offset 0x180d04170
		Virtual Method Slot: 65535
