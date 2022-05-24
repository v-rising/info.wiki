Type: ProjectM.ProgressionDependencySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ProgressionDependencySystem/<>c__DisplayClass11_0
		ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _Dependencies
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ForwardDependencies
		Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UserContentDependencies
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_Dependencies:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.PrefabGUID>
		File Offset 0x00E1E1A0
		Ram Offset 0x180e1f3a0
		Virtual Method Slot: 65535

	Method: get_ForwardDependencies:
		Accessibility: Public
		Return Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID, ProjectM.PrefabGUID>
		File Offset 0x00EAA020
		Ram Offset 0x180eab220
		Virtual Method Slot: 65535

	Method: get_UserContentDependencies:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.Shared.UserContentFlags>
		File Offset 0x01F84E80
		Ram Offset 0x181f86080
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BCB7E0
		Ram Offset 0x182bcc9e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BCB8B0
		Ram Offset 0x182bccab0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BCB930
		Ram Offset 0x182bccb30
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
		File Offset 0x02BCB5A0
		Ram Offset 0x182bcc7a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BCBB10
		Ram Offset 0x182bccd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000C3A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BCB550
		Ram Offset 0x182bcc750
		Virtual Method Slot: 65535
