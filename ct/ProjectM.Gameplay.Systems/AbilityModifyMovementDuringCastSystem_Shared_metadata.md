Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/<>c__DisplayClass5_0
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _ModifyMovementDuringCastActivePrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InterruptedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>InterruptModifyMovementDuringCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>InterruptModifyMovementDuringCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>InitializeModifyMovementDuringCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>InitializeModifyMovementDuringCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BE8D40
		Ram Offset 0x182be9f40
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BE8F90
		Ram Offset 0x182bea190
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BE8FD0
		Ram Offset 0x182bea1d0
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
		File Offset 0x02BE8770
		Ram Offset 0x182be9970
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForInterruptModifyMovementDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BE96E0
		Ram Offset 0x182bea8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForInitializeModifyMovementDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BE9580
		Ram Offset 0x182bea780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BE9840
		Ram Offset 0x182beaa40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_InterruptModifyMovementDuringCast_RunWithoutJobSystem_0000012F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BE86D0
		Ram Offset 0x182be98d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_InitializeModifyMovementDuringCast_RunWithoutJobSystem_00000138$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BE8680
		Ram Offset 0x182be9880
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00000141$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BE8720
		Ram Offset 0x182be9920
		Virtual Method Slot: 65535
