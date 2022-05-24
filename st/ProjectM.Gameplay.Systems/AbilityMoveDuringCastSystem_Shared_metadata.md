Type: ProjectM.AbilityMoveDuringCastSystem_Shared:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityMoveDuringCastSystem_Shared/<>c__DisplayClass5_0
		ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeMoveDuringCast
		ProjectM.AbilityMoveDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _CurveCollection
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MoveDuringCastActivePrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>InitializeMoveDuringCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>InitializeMoveDuringCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01221D20
		Ram Offset 0x181222920
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01221F90
		Ram Offset 0x181222b90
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
		File Offset 0x01221920
		Ram Offset 0x181222520
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForInitializeMoveDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012223B0
		Ram Offset 0x181222fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01222510
		Ram Offset 0x181223110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_InitializeMoveDuringCast_RunWithoutJobSystem_00000153$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01221880
		Ram Offset 0x181222480
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000015C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012218D0
		Ram Offset 0x1812224d0
		Virtual Method Slot: 65535
