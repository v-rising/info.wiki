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
		File Offset 0x01223090
		Ram Offset 0x181223c90
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012232C0
		Ram Offset 0x181223ec0
		Virtual Method Slot: 13

	Method: VectorAngle:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x01223980
		Ram Offset 0x181224580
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01222C90
		Ram Offset 0x181223890
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForInitializeRotateDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012236C0
		Ram Offset 0x1812242c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01223820
		Ram Offset 0x181224420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_InitializeRotateDuringCast_RunWithoutJobSystem_0000016F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01222BF0
		Ram Offset 0x1812237f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000178$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01222C40
		Ram Offset 0x181223840
		Virtual Method Slot: 65535
