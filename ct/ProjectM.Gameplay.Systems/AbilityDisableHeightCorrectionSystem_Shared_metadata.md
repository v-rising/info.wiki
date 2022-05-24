Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/<>c__DisplayClass2_0
		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start
		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>DisableHeightCorrectionDuringCast_Start_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>DisableHeightCorrectionDuringCast_Start_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>DisableHeightCorrectionDuringCast_Stop_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>DisableHeightCorrectionDuringCast_Stop_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BE7FC0
		Ram Offset 0x182be91c0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BE8020
		Ram Offset 0x182be9220
		Virtual Method Slot: 13

	Method: DisableModification:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BE7970
		Ram Offset 0x182be8b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: characterEntity
			Type: Unity.Entities.Entity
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
		File Offset 0x02BE7BC0
		Ram Offset 0x182be8dc0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDisableHeightCorrectionDuringCast_Start_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BE83C0
		Ram Offset 0x182be95c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDisableHeightCorrectionDuringCast_Stop_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BE8520
		Ram Offset 0x182be9720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start_RunWithoutJobSystem_000001DB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BE7B20
		Ram Offset 0x182be8d20
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop_RunWithoutJobSystem_000001E4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BE7B70
		Ram Offset 0x182be8d70
		Virtual Method Slot: 65535
