Type: ProjectM.ImprisonedBuffSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ImprisonedBuffSystem/<>c__DisplayClass4_0
		ProjectM.ImprisonedBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: TELEPORT_DISTANCE
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028D4B30
		Ram Offset 0x1828d5d30
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028D4BD0
		Ram Offset 0x1828d5dd0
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
		File Offset 0x028D48C0
		Ram Offset 0x1828d5ac0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028D4E40
		Ram Offset 0x1828d6040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000007A5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028D4870
		Ram Offset 0x1828d5a70
		Virtual Method Slot: 65535
