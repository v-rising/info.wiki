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
		File Offset 0x0121E680
		Ram Offset 0x18121f280
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0121E6E0
		Ram Offset 0x18121f2e0
		Virtual Method Slot: 13

	Method: DisableModification:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121E030
		Ram Offset 0x18121ec30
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0121E280
		Ram Offset 0x18121ee80
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDisableHeightCorrectionDuringCast_Start_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121EA80
		Ram Offset 0x18121f680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDisableHeightCorrectionDuringCast_Stop_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121EBE0
		Ram Offset 0x18121f7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start_RunWithoutJobSystem_000001DB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121E1E0
		Ram Offset 0x18121ede0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop_RunWithoutJobSystem_000001E4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121E230
		Ram Offset 0x18121ee30
		Virtual Method Slot: 65535
