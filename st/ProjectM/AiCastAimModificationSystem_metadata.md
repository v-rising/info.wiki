Type: ProjectM.AiCastAimModificationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Start
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Update

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>Prediction_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>Prediction_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>DirectionInaccuracy_Start_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>DirectionInaccuracy_Start_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>PositionInaccuracy_Start_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>PositionInaccuracy_Start_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>PositionInaccuracy_Update_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>PositionInaccuracy_Update_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>DirectionInaccuracy_Update_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>DirectionInaccuracy_Update_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049585F0
		Ram Offset 0x1849591f0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04958650
		Ram Offset 0x184959250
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
		File Offset 0x04957D80
		Ram Offset 0x184958980
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForPrediction_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049593E0
		Ram Offset 0x184959fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDirectionInaccuracy_Start_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04958E60
		Ram Offset 0x184959a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPositionInaccuracy_Start_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04959120
		Ram Offset 0x184959d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPositionInaccuracy_Update_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04959280
		Ram Offset 0x184959e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDirectionInaccuracy_Update_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04958FC0
		Ram Offset 0x184959bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Prediction_RunWithoutJobSystem_00001472$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04957D30
		Ram Offset 0x184958930
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DirectionInaccuracy_Start_RunWithoutJobSystem_0000147B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04957BF0
		Ram Offset 0x1849587f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PositionInaccuracy_Start_RunWithoutJobSystem_00001484$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04957C90
		Ram Offset 0x184958890
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PositionInaccuracy_Update_RunWithoutJobSystem_0000148D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04957CE0
		Ram Offset 0x1849588e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DirectionInaccuracy_Update_RunWithoutJobSystem_00001496$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04957C40
		Ram Offset 0x184958840
		Virtual Method Slot: 65535
