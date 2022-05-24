Type: ProjectM.ModifyTeamBuffSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ModifyTeamBuffSystem/<>c__DisplayClass2_0
		ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Spawn
		ProjectM.ModifyTeamBuffSystem/ProjectM.<>c__DisplayClass_Update

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>Spawn_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>Spawn_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>Update_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Update_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CD1DE0
		Ram Offset 0x180cd29e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CD1E40
		Ram Offset 0x180cd2a40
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
		File Offset 0x00CD1C00
		Ram Offset 0x180cd2800
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawn_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CD2260
		Ram Offset 0x180cd2e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdate_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CD2490
		Ram Offset 0x180cd3090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Spawn_RunWithoutJobSystem_0000043D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CD1B60
		Ram Offset 0x180cd2760
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Update_RunWithoutJobSystem_00000446$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CD1BB0
		Ram Offset 0x180cd27b0
		Virtual Method Slot: 65535
