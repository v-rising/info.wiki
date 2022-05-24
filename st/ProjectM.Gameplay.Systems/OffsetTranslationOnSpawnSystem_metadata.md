Type: ProjectM.Gameplay.Systems.OffsetTranslationOnSpawnSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.OffsetTranslationOnSpawnSystem/<>c
		ProjectM.Gameplay.Systems.OffsetTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Gameplay.Systems.OffsetTranslationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CD8370
		Ram Offset 0x180cd8f70
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__0_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8920
		Ram Offset 0x1800c9520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 2:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 3:
			Name: offsetTranslationOnSpawn
			Type: ProjectM.OffsetTranslationOnSpawn
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00CD8190
		Ram Offset 0x180cd8d90
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CD85D0
		Ram Offset 0x180cd91d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CD87D0
		Ram Offset 0x180cd93d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001445$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CD80F0
		Ram Offset 0x180cd8cf0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000144C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CD8140
		Ram Offset 0x180cd8d40
		Virtual Method Slot: 65535
