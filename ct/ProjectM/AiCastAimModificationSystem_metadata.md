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
		File Offset 0x022F3520
		Ram Offset 0x1822f4720
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022F3580
		Ram Offset 0x1822f4780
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
		File Offset 0x022F2CB0
		Ram Offset 0x1822f3eb0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForPrediction_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022F4310
		Ram Offset 0x1822f5510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDirectionInaccuracy_Start_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022F3D90
		Ram Offset 0x1822f4f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPositionInaccuracy_Start_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022F4050
		Ram Offset 0x1822f5250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPositionInaccuracy_Update_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022F41B0
		Ram Offset 0x1822f53b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDirectionInaccuracy_Update_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022F3EF0
		Ram Offset 0x1822f50f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Prediction_RunWithoutJobSystem_00001472$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022F2C60
		Ram Offset 0x1822f3e60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DirectionInaccuracy_Start_RunWithoutJobSystem_0000147B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022F2B20
		Ram Offset 0x1822f3d20
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PositionInaccuracy_Start_RunWithoutJobSystem_00001484$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022F2BC0
		Ram Offset 0x1822f3dc0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PositionInaccuracy_Update_RunWithoutJobSystem_0000148D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022F2C10
		Ram Offset 0x1822f3e10
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DirectionInaccuracy_Update_RunWithoutJobSystem_00001496$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022F2B70
		Ram Offset 0x1822f3d70
		Virtual Method Slot: 65535
