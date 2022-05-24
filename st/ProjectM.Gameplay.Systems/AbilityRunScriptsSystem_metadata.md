Type: ProjectM.AbilityRunScriptsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6

	Field: _ScriptMapper
		Type: ProjectM.Scripting.ServerScriptMapper
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob6_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnUpdate_LambdaJob6_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01224F00
		Ram Offset 0x181225b00
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01224F60
		Ram Offset 0x181225b60
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01225620
		Ram Offset 0x181226220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castStartedEvent
			Type: ProjectM.AbilityCastStartedEvent
			Default Value: 
	Method: <OnUpdate>b__2_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01225A60
		Ram Offset 0x181226660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castingState
			Type: ProjectM.AbilityIsCastingState
			Default Value: 
	Method: <OnUpdate>b__2_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01225EA0
		Ram Offset 0x181226aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castFinished
			Type: ProjectM.AbilityCastFinishedEvent
			Default Value: 
	Method: <OnUpdate>b__2_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012262E0
		Ram Offset 0x181226ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castEnded
			Type: ProjectM.AbilityCastEndedEvent
			Default Value: 
	Method: <OnUpdate>b__2_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01226730
		Ram Offset 0x181227330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castFinished
			Type: ProjectM.AbilityPostCastFinishedEvent
			Default Value: 
	Method: <OnUpdate>b__2_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01226B70
		Ram Offset 0x181227770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: castEnded
			Type: ProjectM.AbilityPostCastEndedEvent
			Default Value: 
	Method: <OnUpdate>b__2_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01226FC0
		Ram Offset 0x181227bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityInterruptedEvent
			Type: ProjectM.AbilityInterruptedEvent
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x012245B0
		Ram Offset 0x1812251b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01227400
		Ram Offset 0x181228000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01227560
		Ram Offset 0x181228160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012276C0
		Ram Offset 0x1812282c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01227820
		Ram Offset 0x181228420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob4_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01227980
		Ram Offset 0x181228580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob5_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01227AE0
		Ram Offset 0x1812286e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob6_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01227C40
		Ram Offset 0x181228840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 