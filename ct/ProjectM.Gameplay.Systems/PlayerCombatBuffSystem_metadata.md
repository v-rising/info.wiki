Type: ProjectM.PlayerCombatBuffSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.PlayerCombatBuffSystem/<>c__DisplayClass5_0
		ProjectM.PlayerCombatBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: CHECK_FREQUENCY
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0241A570
		Ram Offset 0x18241b770
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0241A640
		Ram Offset 0x18241b840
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
		File Offset 0x0241A460
		Ram Offset 0x18241b660
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0241A920
		Ram Offset 0x18241bb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000C22$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0241A410
		Ram Offset 0x18241b610
		Virtual Method Slot: 65535
