Type: ProjectM.Hybrid.GetHybridModelLocomotionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass2_0
		ProjectM.Hybrid.GetHybridModelLocomotionSystem/<>c__DisplayClass3_0
		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionDataJob
		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetUseCombatAnimationStateBuffs
		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2
		ProjectM.Hybrid.GetHybridModelLocomotionSystem/ProjectM.Hybrid.<>c__DisplayClass_GetLocomotionStrafeDataJob

	Field: ForceControlledInCombat
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>GetLocomotionDataJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>GetLocomotionDataJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>GetUseCombatAnimationStateBuffs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>GetUseCombatAnimationStateBuffs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>RunGetLocomotionDataJob_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>RunGetLocomotionDataJob_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>GetLocomotionStrafeDataJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>GetLocomotionStrafeDataJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D58FE0
		Ram Offset 0x182d5a1e0
		Virtual Method Slot: 13

	Method: RunGetLocomotionDataJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D59000
		Ram Offset 0x182d5a200
		Virtual Method Slot: 65535

	Method: RunGetLocomotionStrafeDataJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D59490
		Ram Offset 0x182d5a690
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D58790
		Ram Offset 0x182d59990
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetLocomotionDataJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D59610
		Ram Offset 0x182d5a810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetUseCombatAnimationStateBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D59930
		Ram Offset 0x182d5ab30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRunGetLocomotionDataJob_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D59AC0
		Ram Offset 0x182d5acc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetLocomotionStrafeDataJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D597A0
		Ram Offset 0x182d5a9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetLocomotionDataJob_RunWithoutJobSystem_0000009B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D58650
		Ram Offset 0x182d59850
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetUseCombatAnimationStateBuffs_RunWithoutJobSystem_000000A4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D586F0
		Ram Offset 0x182d598f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2_RunWithoutJobSystem_000000AD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D58740
		Ram Offset 0x182d59940
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetLocomotionStrafeDataJob_RunWithoutJobSystem_000000B6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D586A0
		Ram Offset 0x182d598a0
		Virtual Method Slot: 65535
