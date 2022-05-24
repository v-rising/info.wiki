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
		File Offset 0x0295C2B0
		Ram Offset 0x18295d4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stopModeEnum
			Type: ProjectM.Audio.IdleAIStudioEventStopModeEnum
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0295CCE0
		Ram Offset 0x18295dee0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0295CE70
		Ram Offset 0x18295e070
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
		File Offset 0x0295C420
		Ram Offset 0x18295d620
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0295E7A0
		Ram Offset 0x18295f9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0295E930
		Ram Offset 0x18295fb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForIdleAISound_OnAggro_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0295E400
		Ram Offset 0x18295f600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForIdleAISound_OnDeath_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0295E5D0
		Ram Offset 0x18295f7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000027EC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295C380
		Ram Offset 0x18295d580
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000027F5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295C3D0
		Ram Offset 0x18295d5d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_IdleAISound_OnAggro_RunWithoutJobSystem_000027FE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295C2E0
		Ram Offset 0x18295d4e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_IdleAISound_OnDeath_RunWithoutJobSystem_00002807$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295C330
		Ram Offset 0x18295d530
		Virtual Method Slot: 65535
