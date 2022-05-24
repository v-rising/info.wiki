Type: ProjectM.Audio.IdleAISoundSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Audio.IdleAISoundSystem/IdleAISoundEventType
		ProjectM.Audio.IdleAISoundSystem/IdleAISoundEvent
		ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Archetype
		Type: Unity.Entities.EntityArchetype
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>IdleAISound_OnAggro_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>IdleAISound_OnAggro_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>IdleAISound_OnDeath_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>IdleAISound_OnDeath_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: ConvertFromIdleAIStop:
		Accessibility: Private
		Return Type: ProjectM.Audio.StudioEventStopModeEnum
		File Offset 0x04ACCAB0
		Ram Offset 0x184acd6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stopModeEnum
			Type: ProjectM.Audio.IdleAIStudioEventStopModeEnum
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04ACD4E0
		Ram Offset 0x184ace0e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04ACD670
		Ram Offset 0x184ace270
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
		File Offset 0x04ACCC20
		Ram Offset 0x184acd820
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04ACEFA0
		Ram Offset 0x184acfba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04ACF130
		Ram Offset 0x184acfd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForIdleAISound_OnAggro_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04ACEC00
		Ram Offset 0x184acf800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForIdleAISound_OnDeath_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04ACEDD0
		Ram Offset 0x184acf9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000027EC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACCB80
		Ram Offset 0x184acd780
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000027F5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACCBD0
		Ram Offset 0x184acd7d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_IdleAISound_OnAggro_RunWithoutJobSystem_000027FE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACCAE0
		Ram Offset 0x184acd6e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_IdleAISound_OnDeath_RunWithoutJobSystem_00002807$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACCB30
		Ram Offset 0x184acd730
		Virtual Method Slot: 65535
