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
		File Offset 0x01411FE0
		Ram Offset 0x181412be0
		Virtual Method Slot: 13

	Method: RunGetLocomotionDataJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01412000
		Ram Offset 0x181412c00
		Virtual Method Slot: 65535

	Method: RunGetLocomotionStrafeDataJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01412490
		Ram Offset 0x181413090
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01411790
		Ram Offset 0x181412390
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetLocomotionDataJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01412610
		Ram Offset 0x181413210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetUseCombatAnimationStateBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01412930
		Ram Offset 0x181413530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRunGetLocomotionDataJob_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01412AC0
		Ram Offset 0x1814136c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetLocomotionStrafeDataJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x014127A0
		Ram Offset 0x1814133a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetLocomotionDataJob_RunWithoutJobSystem_0000009B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01411650
		Ram Offset 0x181412250
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetUseCombatAnimationStateBuffs_RunWithoutJobSystem_000000A4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x014116F0
		Ram Offset 0x1814122f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RunGetLocomotionDataJob_LambdaJob2_RunWithoutJobSystem_000000AD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01411740
		Ram Offset 0x181412340
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetLocomotionStrafeDataJob_RunWithoutJobSystem_000000B6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x014116A0
		Ram Offset 0x1814122a0
		Virtual Method Slot: 65535
