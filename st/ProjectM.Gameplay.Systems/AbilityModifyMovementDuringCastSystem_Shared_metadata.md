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
		File Offset 0x0121F400
		Ram Offset 0x181220000
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0121F650
		Ram Offset 0x181220250
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0121F690
		Ram Offset 0x181220290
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
		File Offset 0x0121EE30
		Ram Offset 0x18121fa30
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForInterruptModifyMovementDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121FDA0
		Ram Offset 0x1812209a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForInitializeModifyMovementDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121FC40
		Ram Offset 0x181220840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121FF00
		Ram Offset 0x181220b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_InterruptModifyMovementDuringCast_RunWithoutJobSystem_0000012F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121ED90
		Ram Offset 0x18121f990
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_InitializeModifyMovementDuringCast_RunWithoutJobSystem_00000138$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121ED40
		Ram Offset 0x18121f940
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00000141$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121EDE0
		Ram Offset 0x18121f9e0
		Virtual Method Slot: 65535
