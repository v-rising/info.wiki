Type: ProjectM.Shared.Systems.FollowerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.FollowerSystem/<>c__DisplayClass6_0
		ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Shared.Systems.FollowerSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1

	Static Field: MIN_FOLLOW_DISTANCE
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: MAX_FOLLOW_DISTANCE
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: MIN_SPREAD_DISTANCE
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: UPDATE_OFFSET_FREQUENCY
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Field: _Barrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02796140
		Ram Offset 0x182797340
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027961A0
		Ram Offset 0x1827973a0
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
		File Offset 0x02795D10
		Ram Offset 0x182796f10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02796520
		Ram Offset 0x182797720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x027966B0
		Ram Offset 0x1827978b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000000F7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02795C70
		Ram Offset 0x182796e70
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000100$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02795CC0
		Ram Offset 0x182796ec0
		Virtual Method Slot: 65535
