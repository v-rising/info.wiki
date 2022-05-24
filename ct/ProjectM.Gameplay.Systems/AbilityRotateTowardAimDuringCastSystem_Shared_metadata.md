Type: ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/<>c__DisplayClass4_0
		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeRotateDuringCast
		ProjectM.AbilityRotateTowardAimDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _CurveCollection
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RotateDuringCastActivePrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>InitializeRotateDuringCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>InitializeRotateDuringCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BEC9D0
		Ram Offset 0x182bedbd0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BECC00
		Ram Offset 0x182bede00
		Virtual Method Slot: 13

	Method: VectorAngle:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x02BED2C0
		Ram Offset 0x182bee4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p1
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: p2
			Type: Unity.Mathematics.float2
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
		File Offset 0x02BEC5D0
		Ram Offset 0x182bed7d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForInitializeRotateDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BED000
		Ram Offset 0x182bee200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BED160
		Ram Offset 0x182bee360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_InitializeRotateDuringCast_RunWithoutJobSystem_0000016F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BEC530
		Ram Offset 0x182bed730
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000178$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BEC580
		Ram Offset 0x182bed780
		Virtual Method Slot: 65535
